# Phase 6 — Session 8: Home Screen
**Estimated time: 45 minutes**

---

## Today's Objective

Build the Home Screen that shows the start actor, the target actor, and a
"New Game" button. When the user taps New Game the app navigates to the Game
Screen.

---

## Part 1: `lib/screens/home_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import '../providers/game_provider.dart';
import '../models/actor.dart';

class HomeScreen extends ConsumerStatefulWidget {
  const HomeScreen({super.key});

  @override
  ConsumerState<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends ConsumerState<HomeScreen> {
  @override
  void initState() {
    super.initState();
    // Start a game as soon as the home screen mounts
    Future.microtask(() => ref.read(gameProvider.notifier).startNewGame());
  }

  @override
  Widget build(BuildContext context) {
    final game = ref.watch(gameProvider);

    return Scaffold(
      backgroundColor: const Color(0xFF0D1117),
      appBar: AppBar(
        title: const Text(
          '6° of Bacon',
          style: TextStyle(fontWeight: FontWeight.w800, fontSize: 22),
        ),
        backgroundColor: const Color(0xFF0D1117),
        elevation: 0,
      ),
      body: game.isLoading
          ? const Center(child: CircularProgressIndicator())
          : game.error != null && game.startActor == null
              ? _ErrorView(
                  message: game.error!,
                  onRetry: () => ref.read(gameProvider.notifier).startNewGame(),
                )
              : _GameReadyView(game: game),
    );
  }
}

// ── Sub-widgets ──────────────────────────────────────────────────────

class _GameReadyView extends ConsumerWidget {
  final dynamic game; // GameState

  const _GameReadyView({required this.game});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Padding(
      padding: const EdgeInsets.all(24),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          const Text(
            'Can you connect them?',
            style: TextStyle(color: Color(0xFF718096), fontSize: 14),
          ),
          const SizedBox(height: 32),

          // Start actor card
          _ActorCard(
            label: 'Start',
            actor: game.startActor,
            color: const Color(0xFF2B6CB0),
          ),

          // Arrow
          const Padding(
            padding: EdgeInsets.symmetric(vertical: 20),
            child: Icon(Icons.arrow_downward, color: Color(0xFF4A5568), size: 32),
          ),

          // Target actor card
          _ActorCard(
            label: 'Target',
            actor: game.targetActor,
            color: const Color(0xFFC05621),
          ),

          const SizedBox(height: 48),

          // New Game button
          SizedBox(
            width: double.infinity,
            child: ElevatedButton(
              style: ElevatedButton.styleFrom(
                backgroundColor: const Color(0xFF38A169),
                foregroundColor: Colors.white,
                padding: const EdgeInsets.symmetric(vertical: 16),
                shape: RoundedRectangleBorder(
                  borderRadius: BorderRadius.circular(12),
                ),
              ),
              onPressed: () => context.push('/game'),
              child: const Text(
                'Play',
                style: TextStyle(fontSize: 18, fontWeight: FontWeight.w700),
              ),
            ),
          ),

          const SizedBox(height: 12),

          // Shuffle — load different actors
          TextButton(
            onPressed: () => ref.read(gameProvider.notifier).startNewGame(),
            child: const Text(
              'Shuffle actors',
              style: TextStyle(color: Color(0xFF718096)),
            ),
          ),
        ],
      ),
    );
  }
}

class _ActorCard extends StatelessWidget {
  final String label;
  final dynamic actor; // Actor
  final Color color;

  const _ActorCard({required this.label, required this.actor, required this.color});

  @override
  Widget build(BuildContext context) {
    return Container(
      width: double.infinity,
      padding: const EdgeInsets.all(20),
      decoration: BoxDecoration(
        color: const Color(0xFF1A202C),
        borderRadius: BorderRadius.circular(12),
        border: Border.all(color: color, width: 1.5),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            label.toUpperCase(),
            style: TextStyle(
              fontSize: 11,
              fontWeight: FontWeight.w700,
              color: color,
              letterSpacing: 1.2,
            ),
          ),
          const SizedBox(height: 4),
          Text(
            actor?.name ?? '—',
            style: const TextStyle(
              fontSize: 22,
              fontWeight: FontWeight.w800,
              color: Color(0xFFE2E8F0),
            ),
          ),
          if (actor?.baconNumber != null) ...[
            const SizedBox(height: 4),
            Text(
              'Bacon #${actor.baconNumber}',
              style: const TextStyle(fontSize: 13, color: Color(0xFF718096)),
            ),
          ],
        ],
      ),
    );
  }
}

class _ErrorView extends StatelessWidget {
  final String message;
  final VoidCallback onRetry;

  const _ErrorView({required this.message, required this.onRetry});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(Icons.wifi_off, size: 64, color: Color(0xFFFC8181)),
            const SizedBox(height: 16),
            Text(
              message,
              textAlign: TextAlign.center,
              style: const TextStyle(color: Color(0xFFFC8181)),
            ),
            const SizedBox(height: 24),
            ElevatedButton(
              onPressed: onRetry,
              child: const Text('Retry'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## Part 2: Set Up `go_router` Navigation

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'screens/home_screen.dart';
import 'screens/game_screen.dart';
import 'screens/result_screen.dart';

final _router = GoRouter(
  routes: [
    GoRoute(path: '/', builder: (_, __) => const HomeScreen()),
    GoRoute(path: '/game', builder: (_, __) => const GameScreen()),
    GoRoute(path: '/result', builder: (_, __) => const ResultScreen()),
  ],
);

void main() {
  runApp(const ProviderScope(child: BaconApp()));
}

class BaconApp extends StatelessWidget {
  const BaconApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: '6° of Bacon',
      debugShowCheckedModeBanner: false,
      routerConfig: _router,
      theme: ThemeData.dark().copyWith(
        colorScheme: ColorScheme.dark(
          primary: const Color(0xFF63B3ED),
          secondary: const Color(0xFF68D391),
          surface: const Color(0xFF1A202C),
        ),
        scaffoldBackgroundColor: const Color(0xFF0D1117),
      ),
    );
  }
}
```

Create stub screens for `/game` and `/result` so the router compiles:

```dart
// lib/screens/game_screen.dart (stub)
import 'package:flutter/material.dart';
class GameScreen extends StatelessWidget {
  const GameScreen({super.key});
  @override
  Widget build(BuildContext context) => const Scaffold(body: Center(child: Text('Game')));
}

// lib/screens/result_screen.dart (stub)
import 'package:flutter/material.dart';
class ResultScreen extends StatelessWidget {
  const ResultScreen({super.key});
  @override
  Widget build(BuildContext context) => const Scaffold(body: Center(child: Text('Result')));
}
```

---

## Concepts Practiced

- **`ConsumerStatefulWidget`** — combines Flutter `StatefulWidget` with Riverpod access
- **`Future.microtask`** — defers an async call to after the first `build()`
- **`context.push('/game')`** — `go_router` navigation (pushes onto stack)
- **`double.infinity` width** — full-width button

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Home screen shows start and target actor names pulled from the API
- [ ] A loading spinner shows while the game loads
- [ ] An error screen with Retry appears if the API is unreachable
- [ ] Tapping "Play" navigates to `/game` (stub screen is fine for now)
- [ ] "Shuffle actors" fetches new actors without leaving the screen

---

## Up Next

Session 9: Game screen — movie grid with tap-to-select.
