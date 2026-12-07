# ChargeMeter (Android starter project)

A native Android charging monitor starter app. It reads Android battery telemetry, estimates battery-side power (voltage × current), displays a live dashboard and trend graph, and saves periodic readings locally.

## Build from a phone (cloud build)
1. Extract this ZIP.
2. Create a GitHub repository named `ChargeMeter`.
3. Upload the extracted files and folders to the repository root (keep `.github/workflows/android.yml`).
4. Open the repository's **Actions** tab.
5. Select **Build ChargeMeter APK** and tap **Run workflow** (or push a commit).
6. Open the completed workflow run, scroll to **Artifacts**, and download `ChargeMeter-debug-apk`.
7. Extract the artifact ZIP and install `app-debug.apk`. Android may ask you to allow installs from your browser/file manager.

## Important measurement limits
- `BATTERY_PROPERTY_CURRENT_NOW` and `BATTERY_PROPERTY_CURRENT_AVERAGE` are device-dependent. Some phones return zero or unavailable values.
- The app uses absolute current because Android devices may report charge/discharge direction differently.
- Displayed watts are an estimate of battery-side electrical power, not guaranteed USB input power. The phone's charging circuitry, conversion losses and system load mean USB input can be higher.
- PD/QC protocol identification is not implemented: Android's standard public battery APIs do not reliably expose the negotiated USB-PD/QC profile.
- Readings are sampled once per second; a reading is saved about every 30 seconds while charging. History is stored locally.

## Project details
- Java + native Android Views (chosen for a lightweight build workflow from a phone).
- Min Android: Android 6.0 (API 23).
- Compile SDK: 35; Java 17; Android Gradle Plugin 8.7.3.
- No account, internet permission, or special runtime permission required.

## Next development steps
1. Add a session model with start/end time and peak/average power.
2. Add a history screen with session charts and export.
3. Add user-configurable charging alerts and notifications.
4. Add optional USB-C Power Delivery negotiation data where device APIs/hardware expose it.
