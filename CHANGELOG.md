## 0.1.1

- Fix a second `startDiscovery()` stopping itself as soon as the first
  stream closed ([#1](https://github.com/AbdeldjalilChougui/bluetooth_spp/issues/1)).
- Every `adapterState` listener now starts with the current state, not only
  the first one ([#2](https://github.com/AbdeldjalilChougui/bluetooth_spp/issues/2)).
- `requestEnable()` throws `BluetoothActivityUnavailableException` on devices
  that have no Bluetooth dialog, and no longer stays busy afterwards ([#3](https://github.com/AbdeldjalilChougui/bluetooth_spp/issues/3)).
- A write interrupted by `close()` fails with `SppNotConnectedException`, as
  documented ([#4](https://github.com/AbdeldjalilChougui/bluetooth_spp/issues/4)).
- The connect timeout no longer changes when the phone's clock is adjusted.

## 0.1.0

- Initial release.
