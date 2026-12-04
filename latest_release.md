## What's Changed

### Bug Fixes
- **Sienci ATC, tools cutting too deep**: after homing or a reset, Sienci's own startup macro replaced the loaded tool's length, so a Z0 set after that made the next tools cut too deep or too shallow. With the Sienci profile, the plugin now clears those startup lines ($N0=G65P200 and $N1=G65P100) when the controller connects. Your own startup lines are left alone.
- After updating, run TLS once and set Z0 again before cutting.

Needs ncSender Pro 2.0.363 or Community 2.0.256. If you also use gSender's tool changer, it needs those two lines: put them back before using it.
