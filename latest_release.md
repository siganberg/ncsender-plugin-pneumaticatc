## What's Changed

### 🐛 Bug Fixes
- **Abort at a drawbar or tool check no longer drags the holder through a cup**: Abort used to drive back to where the tool change started, and it did so with the spindle still down in the slot. It now only retracts to safe Z and stops above the slot. A fork is left sideways first, then up, as always.
- **Measure all tools used the slot number as the tool number**: with Tool ID numbering, a tool whose ID differs from its slot (for example T14 in slot 3) was listed and requested as the wrong tool. The list now shows the real tool for each slot and measures that one.
- **Measure all tools dialogs were cut off** at the top and bottom of the plugin window. They now fit inside it and the list scrolls.

### 🔧 Improvements
- **Measure all tools shows the change**: each measured tool shows how much its length moved, for example `-73.140 → -73.135 (+0.005)`.
