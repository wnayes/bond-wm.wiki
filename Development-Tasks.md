## Features

### General
- [ ] Transient window handling
- [ ] Urgent window handling
- [ ] Window resize by mouse
- [ ] ICCCM Compliance
- [ ] EWMH Compliance
- [ ] Refine the way code registers shortcuts (less picky about casing)

### Frames
- [ ] Minimize buttons in titlebars
- [ ] Maximize buttons in titlebars
- [ ] Add window icons to titlebars

### Desktop
- [ ] Shortcuts to send window directly to tag
- [ ] Select multiple tags at once
- [ ] Mouse selection box over desktop area (out of scope?)

### Big Ideas
- [ ] Configuration (pluggable frames/desktops?)

### "There Are No Bad Ideas" Ideas
- [ ] React server components across the main/renderer boundary


## Issues

- [ ] Drag and drop not working in Chromium-based windows (VS Code)
- [ ] Intermittent input focus loss issues
    - Lost if switching tag from a tag that currently has focus to another one.
    - Mouse movement not detected on desktop, prevents enternotify from working sometimes.
- [ ] Win+O switches windows into inactive tags if tags differ between windows
- [ ] Windows too big after leaving fullscreen