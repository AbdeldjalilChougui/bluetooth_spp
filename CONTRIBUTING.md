# Contributing to bluetooth_spp

Bug reports, fixes and ideas are welcome. Reports from real devices help the
most: the emulator has no Bluetooth Classic device to talk to.

## Reporting a bug

Open an issue with:

- the `bluetooth_spp` and Flutter versions,
- the phone and its Android version,
- the device on the other side (model, paired or not),
- the call with its options, and the exception type and message,
- the `adb logcat` lines around the failure, if you can.

Bluetooth addresses identify a device. You can replace them.

## Working on the code

```sh
flutter pub get
dart format lib test
flutter analyze
flutter test
```

The Kotlin tests run through the example app:

```sh
cd example
flutter build apk --debug
cd android
./gradlew :bluetooth_spp:testDebugUnitTest
```

CI runs both.

### Where things go

- Logic that doesn't need Android (queues, parsing, error mapping) lives in its
  own small Kotlin class with a JUnit test. Keep `BluetoothSppPlugin` thin.
- Nothing may block the Android main thread. Connect, read, write and close run
  on background threads.
- Every new error code needs a constant in `ErrorCodes.kt` and a case in
  `BluetoothSppException.fromPlatformException`.
- `example/integration_test` runs on a device or emulator, see the README.

### Pull requests

- Keep one change per pull request, with a test that fails without it.
- Add a line to `CHANGELOG.md` under the next version.
- Document public members, and update the README when behaviour changes.
