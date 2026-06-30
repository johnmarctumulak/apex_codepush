# ApexCodePush CLI

The official CLI tool for deploying Flutter applications to an ApexCodePush server. It replaces platform-specific deployment scripts (`.bat` or `.sh`) with a unified, cross-platform Dart command.

## Installation

You can activate this CLI globally using Dart:

```bash
dart pub global activate --source path /path/to/apex_codepush
```
*(Note: If you publish this to pub.dev in the future, users will just run `dart pub global activate apex_codepush`)*

Or you can use it directly inside your project by adding it as a dev dependency in your `pubspec.yaml`.

## Usage

Navigate to your Flutter project directory and run:

```bash
dart run apex_codepush --app-id="<YOUR_APP_ID>" --api-key="<YOUR_API_KEY>"
```

### Required Arguments:
* `-i`, `--app-id`: Your App ID generated from the ApexCodePush Dashboard.
* `-k`, `--api-key`: Your App API Secret Token.

### Optional Arguments:
* `-u`, `--server-url`: Defaults to `https://apexcodepush.johnmarctumulak.com/api/updates/upload`. Use this if you are self-hosting the dashboard.
* `-p`, `--platform`: `android` (default) or `ios`.
* `-n`, `--notes`: Release notes for the patch (Default: "Auto-deployed via ApexCodePush CLI").

### Example

```bash
dart run apex_codepush \
  --app-id="019f0a11-30a9-713a-9873-3d2f6559c23e" \
  --api-key="YOUR_SECRET" \
  --notes="Fixed minor bugs in the dashboard"
```

## What it does under the hood
1. Runs `flutter clean` and `flutter pub get`.
2. Runs `flutter build apk --release` (or `ios`).
3. Extracts your app's `version` from `pubspec.yaml`.
4. Securely uploads the built artifact to your ApexCodePush server via a multipart API request.
