# KStudio Labs desktop - shared spec

One spec for the two desktop builds: the Rust app (current) and the Blood app (new).
The web build follows it where it applies. A screen is checked against this, not against
what either build happens to do.

## 1. Window

1. One resizable window, dark, default size 1180x760. It opens at that size, not maximised.
2. Minimum size 960x600. Nothing overlaps or clips at either size.
3. Title: `KStudio Labs`.

## 2. Rows, top to bottom

1. **Selftest bar.** Its own row at the top, full width, 28 pt high. It never sits on top of
   anything: the toolbar starts below it. Text is one line: `SELFTEST OK - <model> - <ms> ms - <W>x<H>`
   or `SELFTEST FAIL - <reason>` in the error colour. A failure keeps the bar red for the
   whole session; it does not flicker back to OK.
2. **Toolbar.** One row, 40 pt high, never wrapped. Left to right: app name, `Open photo`,
   the cache path (truncated from the left with an ellipsis, full path on hover), a spacer,
   `Zoom` control, `Run`, `Run all in tab`, three icon buttons, the version label.
   No control is ever clipped by the row above or below it.

## 3. Columns

1. **Left, jobs.** Fixed 260 pt. Header `Jobs` with a total count. Filter chips: `All`,
   `Ready`, `Running`, `Failed`, each with its own count. One row per job: name, state dot,
   and the last run time. The selected row is visibly selected.
2. **Middle, work.** Flexible width. Three stacked panels: **Original** (the loaded photo),
   **Result** (the last output), **Run detail** (job, model, size, duration, exit state).
   Each panel has a label row above its content. A label is never drawn over its image, and
   an image is always fully inside its panel: fit to width, never cropped at the edge.
3. **Right, log.** Fixed 320 pt. One line per event, monospace, newest at the bottom.
   A filter box at the top filters by substring, case-insensitive. Each line shows time,
   level, and message. The panel scrolls; it does not grow the window.

## 4. Running a job

1. `Run` runs the selected job on the loaded photo. `Run all in tab` runs every job in the
   current tab, in list order.
2. While running: the job row shows `Running`, `Run` is disabled, the log gets a start line.
3. On success: the Result panel shows the output, the job row shows `Ready`, the log gets one
   line with duration in ms and output size.
4. On failure: the job row shows `Failed`, the Result panel keeps the previous image, the log
   gets one line with the error text exactly as the model or host reported it. No stack trace
   in the UI; the log line is enough to act on.
5. On timeout: same as failure, with `timeout after <n> s` in the log line, and the job row
   returns to `Ready` (not stuck at `Running`).
6. Running with no photo loaded: `Run` is disabled and the log says `no photo loaded`. Nothing
   starts.
7. Every run appends to the log. Nothing is silently swallowed, and no job reports success
   unless it produced an output for that run.

## 5. Proof

A build is not accepted on a green check alone. For each desktop build: a screenshot of the
real window at 1180x760, taken from the running app, with the selftest bar, toolbar, all three
columns and the log visible. Any layout claim is checked in that screenshot at full size.
