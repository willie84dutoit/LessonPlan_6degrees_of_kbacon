# Phase 6 — Session 9: Game Screen — Movie Grid
**Estimated time: 1 hour**

---

## Today's Objective

Build the main game screen: a scrollable grid of movie cards for the current
actor, plus a chain bar at the bottom showing progress.

---

## Part 1: `lib/screens/game_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import '../providers/game_provider.dart';
import '../providers/game_state.dart';
import '../models/movie.dart';
import '../models/chain_item.dart';

class GameScreen extends ConsumerWidget {
  const GameScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final game = ref.watch(gameProvider);

    // Navigate to result when game is complete
    ref.listen(gameProvider, (_, next) {
      if (next.isComplete && next.result != null) {
        context.pushReplacement('/result');
      }
    });

    return Scaffold(
      backgroundColor: const Color(0xFF0D1117),
      appBar: AppBar(
        backgroundColor: const Color(0xFF0D1117),
        elevation: 0,
        leading: IconButton(
          icon: const Icon(Icons.close),
          onPressed: () {
            ref.read(gameProvider.notifier).resetGame();
            context.pop();
          },
        ),
        title: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              '6° of Bacon',
              style: TextStyle(fontSize: 16, fontWeight: FontWeight.w800),
            ),
            if (game.targetActor != null)
              Text(
                'Find: ${game.targetActor!.name}',
                style: const TextStyle(fontSize: 12, color: Color(0xFF718096)),
              ),
          ],
        ),
        actions: [
          Padding(
            padding: const EdgeInsets.only(right: 16),
            child: Center(
              child: Text(
                '${game.degrees}°',
                style: const TextStyle(
                  fontSize: 20,
                  fontWeight: FontWeight.w800,
                  color: Color(0xFFF6AD55),
                ),
              ),
            ),
          ),
        ],
      ),
      body: Stack(
        children: [
          // Main content
          Column(
            children: [
              // Error banner
              if (game.error != null && !game.isLoading)
                _ErrorBanner(
                  message: game.error!,
                  onRetry: () => ref.read(gameProvider.notifier).retryLoad(),
                ),

              // Grid (takes all remaining space)
              Expanded(
                child: game.isLoading
                    ? const Center(child: CircularProgressIndicator())
                    : game.currentView == GameView.movies
                        ? _MovieGrid(
                            movies: game.contentItems.cast<Movie>().toList(),
                            chainIds: game.chainIds,
                            onMovieTap: (movie) =>
                                ref.read(gameProvider.notifier).selectMovie(movie),
                          )
                        : const SizedBox.shrink(), // Cast grid next session
              ),

              // Chain bar pinned at the bottom
              _ChainBar(chain: game.chain),
            ],
          ),

          // Submit button overlay (appears when target reached)
          if (game.isTargetReached && !game.isComplete)
            Positioned(
              bottom: 80,
              left: 24,
              right: 24,
              child: ElevatedButton(
                style: ElevatedButton.styleFrom(
                  backgroundColor: const Color(0xFF38A169),
                  foregroundColor: Colors.white,
                  padding: const EdgeInsets.symmetric(vertical: 14),
                  shape: RoundedRectangleBorder(
                    borderRadius: BorderRadius.circular(12),
                  ),
                ),
                onPressed: () => ref.read(gameProvider.notifier).submitChain(),
                child: const Text(
                  'Submit Chain 🎉',
                  style: TextStyle(fontSize: 17, fontWeight: FontWeight.w700),
                ),
              ),
            ),
        ],
      ),
    );
  }
}

// ── Movie Grid ────────────────────────────────────────────────────────

class _MovieGrid extends StatelessWidget {
  final List<Movie> movies;
  final List<String> chainIds;
  final void Function(Movie) onMovieTap;

  const _MovieGrid({
    required this.movies,
    required this.chainIds,
    required this.onMovieTap,
  });

  @override
  Widget build(BuildContext context) {
    if (movies.isEmpty) {
      return const Center(
        child: Text('No movies found.', style: TextStyle(color: Color(0xFF718096))),
      );
    }

    return GridView.builder(
      padding: const EdgeInsets.all(12),
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        crossAxisSpacing: 8,
        mainAxisSpacing: 8,
        childAspectRatio: 2.2,
      ),
      itemCount: movies.length,
      itemBuilder: (context, index) {
        final movie = movies[index];
        final inChain = chainIds.contains(movie.id);
        return _MovieCard(
          movie: movie,
          inChain: inChain,
          onTap: inChain ? null : () => onMovieTap(movie),
        );
      },
    );
  }
}

class _MovieCard extends StatelessWidget {
  final Movie movie;
  final bool inChain;
  final VoidCallback? onTap;

  const _MovieCard({
    required this.movie,
    required this.inChain,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return AnimatedOpacity(
      duration: const Duration(milliseconds: 200),
      opacity: inChain ? 0.35 : 1.0,
      child: Material(
        color: const Color(0xFF1A202C),
        borderRadius: BorderRadius.circular(8),
        child: InkWell(
          onTap: onTap,
          borderRadius: BorderRadius.circular(8),
          child: Container(
            padding: const EdgeInsets.all(12),
            decoration: BoxDecoration(
              borderRadius: BorderRadius.circular(8),
              border: Border.all(
                color: const Color(0xFF2D3748),
              ),
            ),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                Text(
                  movie.title,
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(
                    fontWeight: FontWeight.w700,
                    fontSize: 13,
                    color: Color(0xFFE2E8F0),
                  ),
                ),
                if (movie.year != null) ...[
                  const SizedBox(height: 2),
                  Text(
                    '${movie.year}',
                    style: const TextStyle(fontSize: 11, color: Color(0xFF718096)),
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

// ── Chain Bar ─────────────────────────────────────────────────────────

class _ChainBar extends StatelessWidget {
  final List<ChainItem> chain;

  const _ChainBar({required this.chain});

  @override
  Widget build(BuildContext context) {
    return Container(
      height: 60,
      decoration: const BoxDecoration(
        color: Color(0xFF171923),
        border: Border(top: BorderSide(color: Color(0xFF2D3748))),
      ),
      child: ListView.separated(
        scrollDirection: Axis.horizontal,
        padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 12),
        itemCount: chain.length,
        separatorBuilder: (_, __) => const Padding(
          padding: EdgeInsets.symmetric(horizontal: 4),
          child: Icon(Icons.chevron_right, color: Color(0xFF4A5568), size: 18),
        ),
        itemBuilder: (context, index) {
          final item = chain[index];
          return _ChainChip(item: item);
        },
      ),
    );
  }
}

class _ChainChip extends StatelessWidget {
  final ChainItem item;

  const _ChainChip({required this.item});

  @override
  Widget build(BuildContext context) {
    final color = item.isActor
        ? const Color(0xFF2B6CB0)
        : const Color(0xFF276749);
    final textColor = item.isActor
        ? const Color(0xFFBEE3F8)
        : const Color(0xFFC6F6D5);

    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 4),
      decoration: BoxDecoration(
        color: color,
        borderRadius: BorderRadius.circular(999),
      ),
      child: Text(
        item.displayName,
        style: TextStyle(
          fontSize: 11,
          fontWeight: FontWeight.w600,
          color: textColor,
        ),
        overflow: TextOverflow.ellipsis,
      ),
    );
  }
}

// ── Error Banner ──────────────────────────────────────────────────────

class _ErrorBanner extends StatelessWidget {
  final String message;
  final VoidCallback onRetry;

  const _ErrorBanner({required this.message, required this.onRetry});

  @override
  Widget build(BuildContext context) {
    return Container(
      color: const Color(0xFF2D1515),
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
      child: Row(
        children: [
          const Icon(Icons.warning_amber, color: Color(0xFFFC8181), size: 18),
          const SizedBox(width: 8),
          Expanded(
            child: Text(
              message,
              style: const TextStyle(color: Color(0xFFFC8181), fontSize: 13),
            ),
          ),
          TextButton(
            onPressed: onRetry,
            child: const Text('Retry', style: TextStyle(color: Color(0xFFFC8181))),
          ),
        ],
      ),
    );
  }
}
```

---

## Part 2: Manual Test

1. Navigate from Home Screen to Game Screen.
2. Kevin Bacon's movies appear in the grid.
3. Tap a movie — loading spinner appears, then cast placeholder appears.
4. Chain bar shows `[Kevin Bacon] › [Movie Title]`.
5. Degree counter shows `1°`.

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Movie grid renders Kevin Bacon's movies from the API
- [ ] Tapping a movie adds it to the chain bar
- [ ] Already-in-chain movies are faded and not tappable
- [ ] The degree counter in the app bar updates
- [ ] Error banner appears with Retry on network failure

---

## Up Next

Session 10: Cast grid — completing the actor → movie → cast → actor loop.
