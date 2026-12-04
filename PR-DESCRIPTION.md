## Add Keydous NJ80 battery support (2.4G + Bluetooth)

Adds battery monitoring for the Keydous NJ80 mechanical keyboard in both
2.4G dongle and Bluetooth modes.

### Device
- Brand / model: Keydous NJ80
- VID:PID: `25A7:2420` (2.4G dongle, `MI=00`, `UP=0001:0006`, 65-byte Feature report, system-exclusive)
- Bluetooth: battery node exposes broadcast name `BT5.0 KB`, read via Windows `DEVPKEY_Bluetooth_Battery`

### Evidence
- 2.4G: reverse-engineered the vendor's Windows driver (`iot_driver.exe`, a Rust/dj_hid_sdk build). Command table confirmed `FEA_CMD_GET_BATTERY = 0x83` and a 65-byte Feature report. On real hardware, a zero-write `GetFeature(0)` returns the battery percentage in `buf[2]`; this was cross-checked against the official driver readout (92%). Transient command-echo frames (`buf[1] = 0x86/0x87`) are rejected, and an all-zero frame is treated as offline.
- Bluetooth: battery percentage is provided by the OS BLE battery service and was cross-checked against the vendor driver (85%). The BLE battery node carries only the MAC and a generic broadcast name, so recognition uses the name on a BLE node; VID:PID lives on a sibling HID collection.

### Changes
- `engine/prototable.h`: new `VAR_KB_KEYDOUS_NJ80` variant and exact-PID entry (placed before the existing `25A7` DURGOD wildcard), with forced display name.
- `engine/family_request.c`: `buf[2]` battery parser plus a zero-write `GetFeature` live query for the system-exclusive collection.
- `core/bluetooth.{c,h}`: pure `octans_bt_is_nj80()` predicate with unit-testable name/type logic.
- `engine/engine.c`: relabel the NJ80 BLE battery node as `Keydous NJ80` / keyboard.
- `tests/test_engine.c`: coverage for BLE recognition, battery parsing (92%, 78%), command-echo rejection, offline frame, and out-of-range values.

Note: the charging-state bit is not established from evidence, so charging status is reported as discharging rather than guessed.

### Verification
- `build.ps1`: all checks passed, 2009/2009 unit-test assertions, zero compiler warnings.
- Live hardware: 2.4G and Bluetooth both report battery percentages matching the vendor driver.
- Sanitized `list --json` excerpt (identifiers redacted):
```json
{
  "name": "Keydous NJ80",
  "brand": "Keydous",
  "vid": "0x25A7",
  "pid": "0x2420",
  "kind": "keyboard",
  "conn": "2.4g",
  "power_state": "discharging",
  "battery_percent": 92
}
```
