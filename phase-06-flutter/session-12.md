# Phase 6 — Session 12: Polish + APK Build
**Estimated time: 1 hour**

---

## Today's Objective

Apply finishing polish, set the app name and icon, build a release APK, and
tag the milestone.

---

## Part 1: App Name and Display Name

Open `android/app/src/main/AndroidManifest.xml` and change `android:label`:

```xml
<application
    android:label="6° of Bacon"
    ...>
```

---

## Part 2: Custom Launcher Icon

Use the `flutter_launcher_icons` package to generate icons from a single image.

Add to `pubspec.yaml` under `dev_dependencies`:

```yaml
dev_dependencies:
  flutter_launcher_icons: ^0.13.1
```

Add configuration (also in `pubspec.yaml`, at root level):

```yaml
flutter_launcher_icons:
  android: true
  ios: false
  image_path: "assets/icon.png"
  min_sdk_android: 21
```

Create `assets/` directory and add a square PNG (at least 1024×1024 px).
A simple dark background with a film strip or "6°" text is sufficient.

Register the assets folder in `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/
```

Generate icons:

```powershell
flutter pub get
dart run flutter_launcher_icons
```

---

## Part 3: Splash Screen

Replace the default white flash by setting the Android window background.

In `android/app/src/main/res/values/styles.xml`:

```xml
<style name="LaunchTheme" parent="@android:style/Theme.Black.NoTitleBar">
    <item name="android:windowBackground">@color/backgroundColor</item>
</style>
```

In `android/app/src/main/res/values/colors.xml` (create if needed):

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="backgroundColor">#0D1117</color>
</resources>
```

---

## Part 4: Performance — `const` Audit

Run the Flutter linter to catch missing `const` constructors:

```powershell
flutter analyze --fatal-infos
```

Any `Prefer const with constant arguments` hint — add `const` keyword to the
constructor call. This reduces widget rebuilds.

---

## Part 5: Build Debug APK

```powershell
flutter build apk --debug
```

Output: `build/app/outputs/flutter-apk/app-debug.apk`

Install on connected device or emulator:

```powershell
flutter install
```

Play the full game on the device.

---

## Part 6: Build Release APK (Unsigned)

For personal testing, an unsigned release build is fine:

```powershell
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

> **Note:** Publishing to the Google Play Store requires keys and a signed APK.
> For this project, the unsigned APK is sufficient to verify the app works.

APK size check (should be under 30 MB):

```powershell
# Windows
(Get-Item "build/app/outputs/flutter-apk/app-release.apk").length / 1MB
```

---

## Part 7: Final Walkthrough Checklist

| Check | Pass? |
|-------|-------|
| App icon visible on device home screen | |
| App name shows "6° of Bacon" | |
| Dark background on launch (no white flash) | |
| Home screen loads actors from API | |
| Full game loop: movies → cast → movies → target | |
| Chain bar updates after every selection | |
| Submit fires and result screen appears | |
| Result screen shows degree count and chain path | |
| Play Again returns to Home with new actors | |
| `flutter analyze` = zero errors | |

---

## Part 8: Git Tag

```powershell
git add .
git commit -m "feat: Flutter mobile app complete"
git tag v0.6-flutter
git log --oneline -5
```

---

## Phase 6 Summary

You have built a native Android game app:

| File | Purpose |
|------|---------|
| `models/actor.dart` | `Actor` with `fromJson` |
| `models/movie.dart` | `Movie` with `fromJson` |
| `models/chain_item.dart` | Sealed `ActorItem`/`MovieItem` |
| `models/api_responses.dart` | Response wrapper models |
| `services/api_service.dart` | All HTTP calls |
| `providers/game_state.dart` | Immutable `GameState` + `copyWith` |
| `providers/game_provider.dart` | `GameNotifier` + `gameProvider` |
| `screens/home_screen.dart` | Actor display + New Game |
| `screens/game_screen.dart` | Movie grid + Cast grid + Chain bar |
| `screens/result_screen.dart` | Success/failure + chain replay |

**Tech used:** Flutter 3, Dart, Riverpod 2, `go_router`, `http`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `flutter build apk --release` completes without errors
- [ ] The APK installs and the full game is playable end-to-end
- [ ] `flutter analyze` reports zero errors
- [ ] `git tag v0.6-flutter` exists

---

## Up Next

**Phase 7: Deploy** — put the Go API and Vue frontend on the internet so
anyone can play the game from their browser.
