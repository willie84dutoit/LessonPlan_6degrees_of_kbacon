# Phase 6 — Session 11: Result Screen + Navigation
**Estimated time: 45 minutes**

---

## Today's Objective

Build the Result Screen that shows whether the chain was valid (with degree
count and path replay) or invalid (with the reason from the API). Wire up
the Play Again button to restart the game.

---

## Part 1: `lib/screens/result_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import '../providers/game_provider.dart';
import '../models/chain_item.dart';

class ResultScreen extends ConsumerWidget {
  const ResultScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final game = ref.watch(gameProvider);
    final result = game.result;

    // Guard: if somehow we land here with no result, go home
    if (result == null) {
      WidgetsBinding.instance.addPostFrameCallback((_) => context.go('/'));
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }

    return Scaffold(
      backgroundColor: const Color(0xFF0D1117),
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Column(
            children: [
              const SizedBox(height: 32),

              // Icon
              Text(
                result.valid ? '🎉' : '❌',
                style: const TextStyle(fontSize: 64),
              ),
              const SizedBox(height: 16),

              // Title
              Text(
                result.valid ? 'You did it!' : 'Invalid Chain',
                style: TextStyle(
                  fontSize: 28,
                  fontWeight: FontWeight.w800,
                  color: result.valid
                      ? const Color(0xFF68D391)
                      : const Color(0xFFFC8181),
                ),
              ),
              const SizedBox(height: 8),

              // Subtitle
              Text(
                result.valid
                    ? 'Connected in ${result.degrees} degree${result.degrees == 1 ? '' : 's'}'
                    : (result.reason ?? 'Your chain did not connect.'),
                style: const TextStyle(
                  fontSize: 16,
                  color: Color(0xFFA0AEC0),
                ),
                textAlign: TextAlign.center,
              ),

              const SizedBox(height: 32),

              // Chain replay (scrollable)
              Expanded(
                child: _ChainReplay(chain: game.chain),
              ),

              const SizedBox(height: 24),

              // Buttons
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
                  onPressed: () async {
                    await ref.read(gameProvider.notifier).resetGame();
                    if (context.mounted) context.go('/');
                  },
                  child: const Text(
                    'Play Again',
                    style: TextStyle(fontSize: 17, fontWeight: FontWeight.w700),
                  ),
                ),
              ),

              const SizedBox(height: 12),

              TextButton(
                onPressed: () => context.go('/game'),
                child: const Text(
                  'Review path',
                  style: TextStyle(color: Color(0xFF718096)),
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

// ── Chain Replay ──────────────────────────────────────────────────────

class _ChainReplay extends StatelessWidget {
  final List<ChainItem> chain;

  const _ChainReplay({required this.chain});

  @override
  Widget build(BuildContext context) {
    if (chain.isEmpty) return const SizedBox.shrink();

    return ListView.separated(
      itemCount: chain.length,
      separatorBuilder: (_, index) => Padding(
        padding: const EdgeInsets.only(left: 20),
        child: Row(
          children: const [
            SizedBox(width: 12),
            Icon(Icons.arrow_downward, size: 16, color: Color(0xFF4A5568)),
          ],
        ),
      ),
      itemBuilder: (context, index) {
        final item = chain[index];
        final isActor = item.isActor;
        return Container(
          padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
          decoration: BoxDecoration(
            color: isActor
                ? const Color(0xFF1A2A4A)
                : const Color(0xFF1A2A1A),
            borderRadius: BorderRadius.circular(8),
            border: Border.all(
              color: isActor
                  ? const Color(0xFF2B6CB0)
                  : const Color(0xFF276749),
            ),
          ),
          child: Row(
            children: [
              Container(
                width: 8,
                height: 8,
                decoration: BoxDecoration(
                  color: isActor
                      ? const Color(0xFF63B3ED)
                      : const Color(0xFF68D391),
                  shape: BoxShape.circle,
                ),
              ),
              const SizedBox(width: 12),
              Expanded(
                child: Text(
                  item.displayName,
                  style: TextStyle(
                    fontWeight: FontWeight.w600,
                    fontSize: 14,
                    color: isActor
                        ? const Color(0xFFBEE3F8)
                        : const Color(0xFFC6F6D5),
                  ),
                ),
              ),
              Text(
                isActor ? 'Actor' : 'Movie',
                style: const TextStyle(
                  fontSize: 11,
                  color: Color(0xFF4A5568),
                ),
              ),
            ],
          ),
        );
      },
    );
  }
}
```

---

## Part 2: Navigation from Game Screen

In `game_screen.dart`, the `ref.listen` block already handles this:

```dart
ref.listen(gameProvider, (_, next) {
  if (next.isComplete && next.result != null) {
    context.pushReplacement('/result');
  }
});
```

`pushReplacement` means the user cannot navigate back to the game screen
using the system back button — they must use "Play Again" or "Review path".

---

## Part 3: Manual Test

Full walkthrough:

1. Home → Play
2. Navigate to the target actor
3. Submit → Result screen shows
4. If valid: green "You did it!" + degree count + chain list
5. If invalid: red "Invalid Chain" + reason
6. Tap "Play Again" → new game starts, returns to Home
7. Tap "Review path" → returns to Game screen with chain intact

---

## Concepts Practiced

- **`context.go('/')` vs `context.push()`** — `go` replaces the entire stack; `push` adds on top
- **`WidgetsBinding.instance.addPostFrameCallback`** — safe redirect after build completes
- **`ListView.separated`** — adds a separator widget between every item
- **Guard clause for missing state** — redirect home if result is null

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Submitting a valid chain shows the green success screen with degree count
- [ ] The chain is replayed as a colour-coded list (blue actors, green movies)
- [ ] Submitting an invalid chain shows the red failure screen with the reason
- [ ] "Play Again" starts a new game and goes back to Home
- [ ] "Review path" goes back to the Game screen with the chain intact

---

## Up Next

Session 12: Polish + APK build — themes, launcher icon, `flutter build apk`, git tag.
