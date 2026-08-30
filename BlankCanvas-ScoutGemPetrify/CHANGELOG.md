# version: 1.1.1
Fixes:
- Changed BepInExPack Dependency
# version: 1.1.2
Fixes:
- Changed hook to target amulet's functions and petrify values tied to it, not the direct petrify values directly. (should work from here)
# version 1.1.3
Fixes:
- fixed weird behaviour where amulets would petrify (or de-petrify) to a certain point, then stops adding petrify. Changed hook to target addpetrify result and not addpetrify property.
# version 1.1.4
Fixes:
- Scout's Ambition not registering. Changed hook to target petrifypersecond and tick results rather than its petrify value
Changes:
- Slightly changed description for further clarity.
- Added Github for feedback