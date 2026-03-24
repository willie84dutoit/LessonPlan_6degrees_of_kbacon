# Phase 6: Flutter Mobile App
## Six Degrees of Kevin Bacon — Mobile

---

## Overview

In this phase you rebuild the Six Degrees of Kevin Bacon game as a native
mobile app using Flutter. The Go API from Phase 3 is already live; Flutter is
the client. You will learn Dart basics, Flutter widget trees, state management
with Riverpod, and HTTP calls — all applied directly to the game.

---

## Why Flutter?

| Concern | Choice | Reason |
|---------|--------|--------|
| Target platform | Android + iOS | Single codebase |
| Language | Dart | Strongly typed, async/await, fast compilation |
| State mgmt | Riverpod | Modern, testable, no `context` threading |
| HTTP | `dio` or `http` package | Straightforward JSON fetching |
| Navigation | `go_router` | Declarative, URL-based |

---

## What You Are Building

A mobile game app with three screens:

```
HomeScreen     → shows start actor and target actor, "New Game" button
GameScreen     → grid of movies or cast members, chain bar at bottom
ResultScreen   → success/failure with chain replay, "Play Again" button
```

---

## Sessions

| # | Title | Key Concepts |
|---|-------|-------------|
| 01 | Flutter Setup + "Hello Bacon" | Install, `flutter create`, `runApp`, `MaterialApp` |
| 02 | Dart Fundamentals | Types, functions, `async/await`, `List`/`Map`, null safety |
| 03 | Widgets + Layouts | `Scaffold`, `Column`, `Row`, `Expanded`, `ListView` |
| 04 | Stateful Widgets + State | `StatefulWidget`, `setState`, counter example |
| 05 | Models + JSON | Dart model classes, `fromJson`/`toJson`, `json_serializable` |
| 06 | HTTP + Riverpod Basics | `http` package, `FutureProvider`, `StateNotifier` |
| 07 | Game Store (Riverpod) | `StateNotifierProvider`, full game state |
| 08 | Home Screen | `ConsumerWidget`, start/target actors, New Game button |
| 09 | Game Screen — Movie Grid | `GridView.builder`, card tap, chain bar |
| 10 | Game Screen — Cast Grid | Switch to cast, actors highlighted, degrees counter |
| 11 | Result Screen + Navigation | `go_router`, success/failure UI, Play Again |
| 12 | Polish + APK Build | Themes, icons, `flutter build apk`, git tag `v0.6-flutter` |

---

## Project Scaffold

```
mobile/
├── pubspec.yaml          ← dependencies
├── lib/
│   ├── main.dart         ← entry point, ProviderScope, GoRouter
│   ├── models/
│   │   ├── actor.dart
│   │   └── movie.dart
│   ├── services/
│   │   └── api_service.dart
│   ├── providers/
│   │   └── game_provider.dart
│   └── screens/
│       ├── home_screen.dart
│       ├── game_screen.dart
│       └── result_screen.dart
└── android/              ← generated
```

---

## Prerequisites

Before starting Phase 6 you must have:

- [ ] Flutter SDK installed (`flutter doctor` shows no critical errors)
- [ ] Android emulator configured (or physical device with USB debug enabled)
- [ ] Go API running and reachable (locally or deployed)
- [ ] `v0.5-vue-frontend` tag committed

---

## Phase Goal

By the end of Phase 6 you will have:

- A working Android APK that plays the game
- Understanding of the Flutter/Dart widget model
- Riverpod state management for complex async state
- git tag `v0.6-flutter`
