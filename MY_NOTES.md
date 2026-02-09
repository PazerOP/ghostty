# Ghostty Performance Stall Investigation

## Symptoms
- Ghostty becomes slower over time (after 6+ hours)
- **10+ second stall when UN-maximizing** (popping out of maximized state)
- Maximizing (normal → maximized) does NOT have the same stall
- Gets worse the longer it runs
- Ubuntu Linux 22.04, Ghostty 1.2.3+

## Root Cause: Scrollback Reflow Under Mutex Lock

### The Stall Chain

```
User un-maximizes window
    ↓
GTK fires glareaResize callback (src/apprt/gtk/class/surface.zig:3235)
    ↓
Surface.sizeCallback() → Surface.resize() (src/Surface.zig:2423-2462)
    ↓
queueIo(.resize) sent to IO thread
    ↓
IO thread: Termio.resize() (src/termio/Termio.zig:463-503)
    ↓
*** renderer_state.mutex.lock() *** (Termio.zig:476)
    ↓
terminal.resize() → Screen.resize() → PageList.resize() → resizeCols()
    ↓
resizeCols() iterates ALL rows (scrollback + active) to reflow  (PageList.zig:1084-1118)
    ↓
With 10MB scrollback after 6+ hours: tens of thousands of rows
    ↓
Each row: cell-by-cell copy, wrap splitting, pin tracking, page allocation
    ↓
*** Blocks for 10+ seconds ***
    ↓
Renderer thread tries mutex.lock() for every frame → ALL frames blocked
    ↓
Complete UI freeze for duration of reflow
```

### Key Evidence

1. **Mutex held during entire reflow** (`src/termio/Termio.zig:474-498`):
   ```zig
   // Enter the critical area that we want to keep small
   {
       self.renderer_state.mutex.lock();       // ← LOCKS
       defer self.renderer_state.mutex.unlock();
       try self.terminal.resize(...)            // ← EXPENSIVE O(n) REFLOW
   }
   ```
   Comment says "keep small" but the resize can take 10+ seconds with large scrollback.

2. **Reflow processes ALL rows** (`src/terminal/PageList.zig:1084-1118`):
   ```zig
   var it = self.rowIterator(.right_down, .{ .screen = .{} }, null);  // ALL rows
   while (it.next()) |row| {
       try reflow_cursor.reflowRow(self, row);  // O(cols) per row
   }
   ```
   No optimization to skip rows, no chunking, no time limit.

3. **Default scrollback is 10MB** (`src/config/Config.zig:1325`):
   ```zig
   @"scrollback-limit": usize = 10_000_000, // 10MB
   ```
   After 6+ hours of terminal use, this can hold tens of thousands of rows.

4. **Both column-increase and column-decrease call resizeCols()** (`PageList.zig:972-991`),
   but column DECREASE (un-maximize) is worse because:
   - Lines split into MORE rows (wrapping) → more total rows created
   - More page allocations needed via `grow()`
   - More cell-by-cell copying required
   - Column INCREASE merges wrapped lines → fewer rows, less work

### Why It Gets Worse Over Time

- Scrollback accumulates over the session lifetime
- No eviction happens during resize - only during `grow()` when `page_size > maxSize()`
- After 6+ hours: scrollback approaches 10MB limit
- All accumulated scrollback must be reflowed on every column-change resize
- Complexity: O(total_scrollback_rows × cols)

## Secondary Issues Found (Not Root Cause)

These are pre-existing and present in both v1.2.3 and HEAD:

### Font Atlas Unbounded Growth
- `src/font/SharedGrid.zig`: Two HashMaps (`codepoints`, `glyphs`) grow without eviction
- Atlas starts at 512×512, doubles when full (512→1024→2048→4096...)
- `syncAtlasTexture()` always uploads ENTIRE atlas to GPU
- `setFontGrid()` resets modified counters, forcing full re-upload
- After 6+ hours: atlas could be 2048+ pixels = 4MB+ GPU upload

### Signal Handler Lifecycle (Pre-existing)
- `src/apprt/gtk/class/window.zig:420`: SplitTree signal connected to `split_tree`
- `src/apprt/gtk/class/window.zig:1471`: Disconnect targets `tab.as(gobject.Object)` (wrong object)
- Signal handlers could accumulate if tabs are created/closed repeatedly
- **Unchanged between v1.2.3 and HEAD** - not a regression

### X11 Blur Sync
- `resizeEvent()` calls `syncBlur()` with synchronous X11 property change
- **Already mitigated in HEAD** with caching (`last_applied_blur_region`)

## Upstream Comparison (v1.2.3 vs HEAD)

Key diff results:
- **Atlas sync code**: UNCHANGED (syncAtlasTexture, setFontGrid identical)
- **Reflow code**: UNCHANGED (resizeCols, reflowRow identical)
- **Mutex in Termio.resize**: UNCHANGED
- **Signal handlers**: UNCHANGED
- **X11 blur**: Improved with caching (HEAD is better)
- **Renderer**: Major refactor (RenderState replaces per-frame clone), with periodic reset every ~100K frames
- **SharedGrid.zig**: Bug fix (errdefer for failed glyph cache insert)
- **glareaResize callback**: UNCHANGED

**Conclusion**: The root cause (reflow under mutex) is a long-standing issue present in both versions.

## Diagnostic Commands for User's "Bad State" System

Run these in another terminal while Ghostty is in the bad state:

```bash
# 1. Memory usage of Ghostty
ps aux | grep ghostty | grep -v grep

# 2. Get Ghostty's PID
GHOSTTY_PID=$(pgrep -x ghostty)

# 3. Detailed memory breakdown
cat /proc/$GHOSTTY_PID/smaps_rollup

# 4. Check scrollback config
grep -i scrollback ~/.config/ghostty/config 2>/dev/null || echo "Using defaults (10MB)"

# 5. Time a resize: un-maximize from command line and time it
# (Do this manually and observe the stall)

# 6. Test if clearing scrollback fixes it:
# In the ghostty terminal, run: clear && printf '\e[3J'
# Then try un-maximizing - if it's fast, scrollback reflow is confirmed
```

## Proposed Fix

### Option A: Prune scrollback before reflow (lowest risk)
Before `resizeCols()`, trim scrollback to a reasonable row count to bound reflow time.

### Option B: Chunked reflow with mutex release
Process reflow in chunks of N rows, releasing and re-acquiring the mutex between chunks.
This lets the renderer draw intermediate states.

### Option C: Async reflow
Build the reflowed page list on a separate copy, then swap atomically under a brief lock.

### Option D: Debounce resize events
Only process the final resize after a settling period (e.g., 100ms).
This avoids redundant intermediate reflows during window manager animations.

**Recommendation**: Option A is simplest and most impactful. Option D is complementary.
