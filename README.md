# SAFEWAY

SAFEWAY is a Flutter app that helps drivers notice potential road hazards and
review what they encountered on a trip. It uses the phone's camera for on-device
hazard detection and GPS for speed feedback.

This public capstone submission documents the Flutter driver app and lists the
[Flutter app and admin dashboard folders](FOLDER_STRUCTURE.md).

## Driver app features and modules

| Module | What it does |
| --- | --- |
| Driver access | Sign in with Google or continue with a temporary guest identity. Eligible builds can restore an existing identity for local access. |
| Driver dashboard | View available location and speed information, your speed threshold, recent alerts, activity totals, and report sync status. |
| Live camera detection | Detect potential hazards such as potholes, debris, obstructions, and construction, alongside nearby road users. A YOLO model runs on the device and overlays detections on the foreground camera view. |
| Hazard alerts and severity | Grade detections as low, medium, high, or critical. Eligible alerts can use speech and vibration when enabled. |
| GPS speed feedback | Display the current GPS speed and warn when it crosses a driver-selected threshold. |
| Trip history and alert details | Record driving sessions, detections, and alerts. Review available trip locations, duration, distance, and alert severity. Eligible saved images can be viewed locally, including offline. |
| Recently Deleted | Review and restore eligible deleted trips or alerts within the applicable recovery window. |
| Local storage and report sync | Queue records on the phone, show pending and completed work, and retry eligible reports when connectivity and authorization allow. Saved images have a separate delivery status. |
| My Reports map | Plot the driver's own reports with available locations. Open the map from an eligible history record to see where it occurred. |
| Community map | Browse eligible shared hazards by supported city or municipality and filter available observations by hazard type or severity. |
| Nearby warnings and municipal summaries | Receive qualifying foreground warnings near shared hazards and, in supported locations, hear an available hazard summary when entering a municipality. |
| Accident-prone areas | View areas with repeated qualifying accident reports where that map layer is available. |
| Settings, account, and privacy | Manage permissions, foreground alerts, voice and vibration, image saving, appearance, account access, and sign-out. View the app version, Privacy Policy, and Terms of Use. |

Live detection requires camera permission and a foreground app. Speed feedback and
location-based warnings require a usable location fix. Shared maps and warnings
also depend on the build, connectivity, and service availability.

## Technologies and system requirements

- Flutter 3.47.1 and a Dart SDK compatible with `^3.11.0`.
- Android SDK, Android platform tools (`adb`), and JDK 17 for local Android development.
- An Android phone with a camera and GPS for live detection and speed feedback.
- TensorFlow Lite for on-device YOLO inference, SQLite through `sqflite` for local
  storage, `flutter_map` for maps, Geolocator for location, Provider for app state,
  and Google Sign-In for registered accounts in supported builds.

## Installation and local run

The commands below apply to an authorized copy of the Flutter source. The
dashboard is represented by blank folders in this submission. Dashboard
source, backend files, full-system setup, dependency manifests, database
schemas, migrations, and initialization scripts are outside this public submission.

For a connected Android debug session, enable USB debugging and connect the phone.
Start the approved isolated local API on your workstation separately. From the
Flutter source root, restore dependencies and use the device ID shown by `adb`.

```powershell
flutter pub get
adb devices -l
$deviceId = 'YOUR_ANDROID_DEVICE_ID'
adb -s $deviceId reverse tcp:8000 tcp:8000
flutter run --debug --flavor local -t lib/main.dart -d $deviceId
```

The Android `local` flavor uses a fixed loopback API address and a separate app
identity. It supports local testing with that isolated API.

### Database setup

The driver app creates its on-device SQLite database on first use and applies
SQLite schema upgrades automatically when opening an older database.

### Environment configuration

The [environment template](.env.example) documents `SAFEWAY_API_URL`. In a build
that permits an API override, Flutter reads this setting through `--dart-define`
at build time. The `.env.example` file is a reference. Leave the setting unset
for the Android `local` flavor, which uses its fixed local address.

## Evaluator access

This GitHub repository is publicly readable. The
[SAFEWAY landing page](https://safeway-website-chi.vercel.app) provides the hosted
project overview and evaluation resources.

## Development team

- Patricia Cabelin
- Jelou Capumpue
- Aldren Luga
