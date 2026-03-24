# Phase 6 — Session 6: HTTP + Riverpod Basics
**Estimated time: 1 hour**

---

## Today's Objective

Write the `ApiService` class that talks to the Go API, then learn the two core
Riverpod patterns: `FutureProvider` (for one-shot async data) and
`StateNotifierProvider` (for mutable state).

---

## Part 1: `lib/services/api_service.dart`

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/actor.dart';
import '../models/movie.dart';
import '../models/api_responses.dart';

class ApiService {
  // Change to your deployed URL in Phase 7
  static const String _baseUrl = 'http://10.0.2.2:8080';
  // 10.0.2.2 is the Android emulator alias for localhost

  final http.Client _client;

  ApiService({http.Client? client}) : _client = client ?? http.Client();

  Future<T> _get<T>(
    String path,
    T Function(Map<String, dynamic>) fromJson,
  ) async {
    final uri = Uri.parse('$_baseUrl$path');
    final response = await _client.get(uri);
    if (response.statusCode != 200) {
      throw ApiException('HTTP ${response.statusCode}: $path');
    }
    final data = jsonDecode(response.body) as Map<String, dynamic>;
    return fromJson(data);
  }

  Future<StartGameResponse> startGame() =>
      _get('/api/game/start', StartGameResponse.fromJson);

  Future<ActorMoviesResponse> getActorMovies(String actorId) =>
      _get('/api/actor/$actorId/movies', ActorMoviesResponse.fromJson);

  Future<MovieCastResponse> getMovieCast(String movieId) =>
      _get('/api/movie/$movieId/cast', MovieCastResponse.fromJson);

  Future<GameResult> completeGame(List<String> chain) async {
    final uri = Uri.parse('$_baseUrl/api/game/complete');
    final response = await _client.post(
      uri,
      headers: {'Content-Type': 'application/json'},
      body: jsonEncode({'chain': chain}),
    );
    if (response.statusCode != 200) {
      throw ApiException('HTTP ${response.statusCode}: /api/game/complete');
    }
    final data = jsonDecode(response.body) as Map<String, dynamic>;
    return GameResult.fromJson(data);
  }
}

class ApiException implements Exception {
  final String message;
  const ApiException(this.message);
  @override
  String toString() => 'ApiException: $message';
}
```

> **`10.0.2.2`** is the Android emulator's special hostname for the host machine's
> `localhost`. If testing on a physical device, use your PC's local IP address
> (e.g., `192.168.1.x`) with the Go server running and Windows Firewall allowing
> port 8080.

---

## Part 2: Riverpod — Core Concepts

Add Riverpod's `ProviderScope` to `main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(
    const ProviderScope(   // ← wraps the entire app
      child: BaconApp(),
    ),
  );
}
```

---

## Part 3: `Provider` and `FutureProvider`

Create `lib/providers/api_provider.dart`:

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../services/api_service.dart';
import '../models/api_responses.dart';

// Singleton service provider
final apiServiceProvider = Provider<ApiService>((ref) => ApiService());

// One-shot async provider — fetches game start once
final startGameProvider = FutureProvider<StartGameResponse>((ref) async {
  final api = ref.read(apiServiceProvider);
  return api.startGame();
});
```

Usage in any `ConsumerWidget`:

```dart
class HomeScreen extends ConsumerWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final asyncGame = ref.watch(startGameProvider);

    return asyncGame.when(
      loading: () => const CircularProgressIndicator(),
      error: (err, _) => Text('Error: $err'),
      data: (game) => Text('Connect to ${game.targetActor.name}!'),
    );
  }
}
```

`asyncValue.when(loading, error, data)` is the standard Riverpod pattern —
it covers all three states without an `if/else` chain.

---

## Part 4: `StateNotifier` for Mutable State

For mutable game state, use `StateNotifier`. Create a simple test notifier:

```dart
// In lib/providers/counter_demo.dart (delete after this session)
import 'package:flutter_riverpod/flutter_riverpod.dart';

class CounterNotifier extends StateNotifier<int> {
  CounterNotifier() : super(0); // initial state

  void increment() => state++;
  void reset() => state = 0;
}

final counterProvider = StateNotifierProvider<CounterNotifier, int>(
  (ref) => CounterNotifier(),
);
```

Consuming it:

```dart
class CounterWidget extends ConsumerWidget {
  const CounterWidget({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    return Column(
      children: [
        Text('$count', style: const TextStyle(fontSize: 48)),
        ElevatedButton(
          onPressed: () => ref.read(counterProvider.notifier).increment(),
          child: const Text('Increment'),
        ),
      ],
    );
  }
}
```

---

## Part 5: Why Riverpod Over `setState`?

| | `setState` | Riverpod |
|--|---|---|
| Scope | Local widget only | App-wide |
| Testability | Hard (needs widget test) | Easy (test the notifier directly) |
| Dependency | Needs `BuildContext` | No `BuildContext` in logic |
| Async | Manual `try/catch` + `mounted` checks | Built-in `AsyncValue` |

---

## Concepts Practiced

- **`http.Client` injection** — pass a mock client in tests instead of real HTTP
- **`10.0.2.2`** — Android emulator loopback alias
- **`ProviderScope`** — root container for all Riverpod providers
- **`asyncValue.when()`** — handles loading / error / data exhaustively
- **`StateNotifier`** — immutable state transitions via `state = newState`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `ApiService.startGame()` compiles and can be called
- [ ] `FutureProvider` correctly shows loading → data using `.when()`
- [ ] `CounterNotifier` increments/resets state and the UI reflects it
- [ ] `ProviderScope` wraps `main()` in `main.dart`

---

## Up Next

Session 7: Full game state with `StateNotifier` — the Riverpod equivalent of the Pinia store.
