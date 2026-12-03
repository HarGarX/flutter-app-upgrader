# flutter-app-upgrader — App Update Feed

> Sparkle/appcast XML feed for delivering in-app update notifications via the Flutter `upgrader` package.

## What This Is

This repository hosts an appcast XML file (Sparkle format) that the Flutter [`upgrader`](https://pub.dev/packages/upgrader) package uses to check for and prompt app updates. It acts as a lightweight update feed endpoint.

## Contents

- `cahier_tablet_appcast.xml` — Appcast for Cahier (Debt Now) tablet app

## Usage

Point the Flutter `upgrader` package to the raw URL of the appcast file:

```dart
Upgrader(
  appcastConfig: AppcastConfiguration(
    url: 'https://raw.githubusercontent.com/HarGarX/flutter-app-upgrader/main/cahier_tablet_appcast.xml',
  ),
)
```

## Updating the Feed

Edit `cahier_tablet_appcast.xml` with the new version number, description, and store URL, then commit and push.
