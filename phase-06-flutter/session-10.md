# Phase 6 — Session 10: Game Screen — Cast Grid
**Estimated time: 45 minutes**

---

## Today's Objective

Add the cast grid to the game screen, completing the actor → movie → cast →
actor navigation loop. When the target actor appears in the cast, the player
can see and select them to unlock the Submit button.

---

## Part 1: `_CastGrid` Widget

Add the following widget to `lib/screens/game_screen.dart` (after `_MovieGrid`):

```dart
class _CastGrid extends StatelessWidget {
  final List<Actor> cast;
  final List<String> chainIds;
  final Actor? targetActor;
  final void Function(Actor) onActorTap;

  const _CastGrid({
    required this.cast,
    required this.chainIds,
    required this.targetActor,
    required this.onActorTap,
  });

  @override
  Widget build(BuildContext context) {
    if (cast.isEmpty) {
      return const Center(
        child: Text('No cast found.', style: TextStyle(color: Color(0xFF718096))),
      );
    }

    return GridView.builder(
      padding: const EdgeInsets.all(12),
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        crossAxisSpacing: 8,
        mainAxisSpacing: 8,
        childAspectRatio: 2.4,
      ),
      itemCount: cast.length,
      itemBuilder: (context, index) {
        final actor = cast[index];
        final inChain = chainIds.contains(actor.id);
        final isTarget = actor.id == targetActor?.id;

        return _ActorCard(
          actor: actor,
          inChain: inChain,
          isTarget: isTarget,
          onTap: inChain ? null : () => onActorTap(actor),
        );
      },
    );
  }
}

class _ActorCard extends StatelessWidget {
  final Actor actor;
  final bool inChain;
  final bool isTarget;
  final VoidCallback? onTap;

  const _ActorCard({
    required this.actor,
    required this.inChain,
    required this.isTarget,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    final borderColor = isTarget
        ? const Color(0xFFF6AD55)      // gold for target
        : const Color(0xFF2D3748);     // default

    return AnimatedOpacity(
      duration: const Duration(milliseconds: 200),
      opacity: inChain ? 0.35 : 1.0,
      child: Material(
        color: isTarget
            ? const Color(0xFF2D2008)   // warm tint for target
            : const Color(0xFF1A202C),
        borderRadius: BorderRadius.circular(8),
        child: InkWell(
          onTap: onTap,
          borderRadius: BorderRadius.circular(8),
          child: Container(
            padding: const EdgeInsets.all(12),
            decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(8),
              border: Border.all(color: borderColor, width: isTarget ? 1.5 : 1.0),
            ),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                if (isTarget)
                  Container(
                    padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 2),
                    margin: const EdgeInsets.only(bottom: 4),
                    decoration: BoxDecoration(
                      color: const Color(0xFFC05621),
                      borderRadius: BorderRadius.circular(4),
                    ),
                    child: const Text(
                      'TARGET',
                      style: TextStyle(
                        fontSize: 9,
                        fontWeight: FontWeight.w700,
                        color: Colors.white,
                        letterSpacing: 0.8,
                      ),
                    ),
                  ),
                Text(
                  actor.name,
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(
                    fontWeight: FontWeight.w700,
                    fontSize: 13,
                    color: Color(0xFFE2E8F0),
                  ),
                ),
                if (actor.baconNumber != null) ...[
                  const SizedBox(height: 2),
                  Text(
                    'Bacon #${actor.baconNumber}',
                    style: const TextStyle(fontSize: 10, color: Color(0xFF718096)),
                  ),
                ],
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

---

## Part 2: Wire `_CastGrid` into the Game Screen

In `GameScreen.build()`, replace the `SizedBox.shrink()` placeholder with:

```dart
: _CastGrid(
    cast: game.contentItems.cast<Actor>().toList(),
    chainIds: game.chainIds,
    targetActor: game.targetActor,
    onActorTap: (actor) =>
        ref.read(gameProvider.notifier).selectActor(actor),
  ),
```

---

## Part 3: Add Actor Name to App Bar

Update the `title` column in the `AppBar` to show the current context:

```dart
title: Column(
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [
    Text(
      game.currentView == GameView.movies
          ? (game.currentActor?.name ?? '—')
          : (game.currentMovie?.title ?? '—'),
      style: const TextStyle(fontSize: 16, fontWeight: FontWeight.w700),
      overflow: TextOverflow.ellipsis,
    ),
    Text(
      game.currentView == GameView.movies ? 'Movies' : 'Cast',
      style: const TextStyle(fontSize: 11, color: Color(0xFF718096)),
    ),
  ],
),
```

---

## Part 4: Full Loop Test

Play a complete navigation path:

1. Home → Play
2. Kevin Bacon's movies appear
3. Tap "Footloose" → Cast grid loads
4. Tap "Tom Cruise" (if present) → His movies load
5. Continue until target actor appears in a cast
6. Target actor has gold border + "TARGET" badge
7. Tap target → Submit button appears
8. Tap Submit → navigates to `/result` (stub for now)

---

## Part 5: Import Cleanup

Add the missing import at the top of `game_screen.dart`:

```dart
import '../models/actor.dart';
```

Run `flutter analyze` to catch any missing imports or type errors:

```powershell
flutter analyze
```

Fix any reported issues before moving on.

---

## Concepts Practiced

- **`.cast<T>().toList()`** — Dart type casting for heterogeneous Riverpod state lists
- **`AnimatedOpacity`** — smooth fade for already-used items
- **Target detection** — passing `targetActor` as a prop, comparing `actor.id`
- **`flutter analyze`** — Dart's static analysis (like `go vet` + ESLint in one)

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Tapping a movie loads and displays its cast
- [ ] The target actor has a gold border and "TARGET" badge in the cast grid
- [ ] Tapping the target actor adds them to the chain and shows Submit
- [ ] Tapping a non-target actor loads their movies (loop continues)
- [ ] `flutter analyze` reports zero errors

---

## Up Next

Session 11: Result screen + navigation — show success/failure and allow Play Again.
