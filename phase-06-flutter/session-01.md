# Phase 6 — Session 1: Flutter Setup + "Hello Bacon"
**Estimated time: 1 hour**

---

## Today's Objective

Install Flutter, create the `mobile/` project scaffold, and render your first
screen with the app name.

---

## Part 1: Install Flutter

### Windows

1. Download the Flutter SDK zip from `flutter.dev/docs/get-started/install/windows`
2. Extract to `C:\flutter` (avoid `Program Files` — no spaces in path)
3. Add `C:\flutter\bin` to your `PATH` environment variable
4. Run the doctor:

```powershell
flutter doctor
```

Expected output (all green or yellow warnings only — red = must fix):

```
[✓] Flutter (Channel stable, 3.x.x)
[✓] Windows Version
[✓] Android toolchain - develop for Android devices
[✓] Android Studio (version X.X)
[!] VS Code (some extensions missing — optional)
[✓] Connected device (emulator or physical)
```

Fix any red items before continuing:
- Missing Android SDK → install Android Studio, accept licenses: `flutter doctor --android-licenses`
- Missing device → open Android Studio AVD Manager, create a Pixel 8 emulator

---

## Part 2: Create the Mobile Project

From the project root:

```powershell
flutter create mobile --org com.example.bacon --platforms android
cd mobile
flutter run
```

You should see the default Flutter counter app on the emulator. Press `q` to stop.

---

## Part 3: Clean the Boilerplate

Replace `lib/main.dart` with:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const BaconApp());
}

class BaconApp extends StatelessWidget {
  const BaconApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: '6° of Bacon',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        colorScheme: ColorScheme.dark(
          primary: const Color(0xFF63B3ED),   // blue
          secondary: const Color(0xFF68D391), // green
          surface: const Color(0xFF1A202C),
        ),
        scaffoldBackgroundColor: const Color(0xFF0D1117),
        cardColor: const Color(0xFF1A202C),
      ),
      home: const HomeScreen(),
    );
  }
}

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          '6° of Bacon',
          style: TextStyle(fontWeight: FontWeight.w800),
        ),
        backgroundColor: const Color(0xFF0D1117),
        elevation: 0,
      ),
      body: const Center(
        child: Text(
          'Hello, Bacon!',
          style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
        ),
      ),
    );
  }
}
```

Run again:

```powershell
flutter run
```

You should see a dark screen with "Hello, Bacon!" centred.

---

## Part 4: Create the Folder Structure

```powershell
# From the mobile/ directory:
New-Item -ItemType Directory -Path lib/models, lib/services, lib/providers, lib/screens
```

Create empty placeholder files so imports resolve:

```powershell
"// TODO" | Set-Content lib/models/actor.dart
"// TODO" | Set-Content lib/models/movie.dart
"// TODO" | Set-Content lib/services/api_service.dart
"// TODO" | Set-Content lib/providers/game_provider.dart
"// TODO" | Set-Content lib/screens/home_screen.dart
"// TODO" | Set-Content lib/screens/game_screen.dart
"// TODO" | Set-Content lib/screens/result_screen.dart
```

---

## Part 5: Add Dependencies

Open `pubspec.yaml` and add to `dependencies:`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.2.0
  flutter_riverpod: ^2.5.1
  go_router: ^13.0.0
```

```powershell
flutter pub get
```

---

## Key Flutter Concepts This Session

| Concept | Description |
|---------|-------------|
| `runApp()` | Inflates the root widget and attaches it to the screen |
| `StatelessWidget` | Widget that never changes after build |
| `build(BuildContext)` | Returns the widget tree for this widget |
| `MaterialApp` | Provides navigation, theme, localisation |
| `ThemeData.dark()` | Dark base theme with `.copyWith()` overrides |
| `Scaffold` | Standard screen skeleton: appBar, body, FAB |

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `flutter doctor` shows no red errors
- [ ] `flutter run` launches on the emulator and shows "Hello, Bacon!" on a dark background
- [ ] The folder structure under `lib/` is created
- [ ] Dependencies are in `pubspec.yaml` and `flutter pub get` succeeds

---

## Up Next

Session 2: Dart fundamentals — types, null safety, async/await, lists and maps.
