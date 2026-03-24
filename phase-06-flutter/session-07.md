# Phase 6 — Session 7: Game Store (Riverpod StateNotifier)
**Estimated time: 1 hour**

---

## Today's Objective

Build the full game `StateNotifier` — the Flutter equivalent of the Pinia
`useGameStore` from Phase 5. All game logic lives here; UI widgets only
read state and call actions.

---

## Part 1: `GameState` Immutable Value Class

Create `lib/providers/game_state.dart`:

```dart
import '../models/actor.dart';
import '../models/movie.dart';
import '../models/chain_item.dart';
import '../models/api_responses.dart';

enum GameView { movies, cast }

class GameState {
  final Actor? startActor;
  final Actor? targetActor;
  final List<ChainItem> chain;
  final GameView currentView;
  final Actor? currentActor;
  final Movie? currentMovie;
  final List<Object> contentItems; // List<Movie> or List<Actor>
  final bool isLoading;
  final String? error;
  final bool isComplete;
  final GameResult? result;

  const GameState({
    this.startActor,
    this.targetActor,
    this.chain = const [],
    this.currentView = GameView.movies,
    this.currentActor,
    this.currentMovie,
    this.contentItems = const [],
    this.isLoading = false,
    this.error,
    this.isComplete = false,
    this.result,
  });

  // Computed
  int get degrees => chain.length ~/ 2;

  List<String> get chainIds => chain.map((c) => c.id).toList();

  bool get isTargetReached =>
    chain.isNotEmpty && chain.last.id == targetActor?.id;

  Actor? get lastActorInChain {
    for (int i = chain.length - 1; i >= 0; i--) {
      if (chain[i].isActor) return (chain[i] as ActorItem).actor;
    }
    return null;
  }

  // copyWith for immutable updates
  GameState copyWith({
    Actor? startActor,
    Actor? targetActor,
    List<ChainItem>? chain,
    GameView? currentView,
    Actor? currentActor,
    Movie? currentMovie,
    List<Object>? contentItems,
    bool? isLoading,
    String? error,
    bool? isComplete,
    GameResult? result,
    bool clearError = false,
    bool clearResult = false,
  }) {
    return GameState(
      startActor: startActor ?? this.startActor,
      targetActor: targetActor ?? this.targetActor,
      chain: chain ?? this.chain,
      currentView: currentView ?? this.currentView,
      currentActor: currentActor ?? this.currentActor,
      currentMovie: currentMovie ?? this.currentMovie,
      contentItems: contentItems ?? this.contentItems,
      isLoading: isLoading ?? this.isLoading,
      error: clearError ? null : (error ?? this.error),
      isComplete: isComplete ?? this.isComplete,
      result: clearResult ? null : (result ?? this.result),
    );
  }
}
```

---

## Part 2: `GameNotifier`

Create `lib/providers/game_provider.dart`:

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../models/actor.dart';
import '../models/movie.dart';
import '../models/chain_item.dart';
import '../services/api_service.dart';
import 'game_state.dart';

class GameNotifier extends StateNotifier<GameState> {
  final ApiService _api;

  GameNotifier(this._api) : super(const GameState());

  // ── Start new game ───────────────────────────────────────────────
  Future<void> startNewGame() async {
    state = const GameState(isLoading: true);
    try {
      final res = await _api.startGame();
      state = GameState(
        startActor: res.startActor,
        targetActor: res.targetActor,
        chain: [ActorItem(res.startActor)],
        currentActor: res.startActor,
        isLoading: true,
      );
      await _loadActorMovies(res.startActor, initial: true);
    } catch (e) {
      state = GameState(error: e.toString(), isLoading: false);
    }
  }

  // ── Load actor movies ────────────────────────────────────────────
  Future<void> _loadActorMovies(Actor actor, {bool initial = false}) async {
    if (!initial) {
      state = state.copyWith(
        currentActor: actor,
        currentView: GameView.movies,
        currentMovie: null,
        isLoading: true,
        clearError: true,
      );
    }
    try {
      final res = await _api.getActorMovies(actor.id);
      state = state.copyWith(
        contentItems: res.movies,
        isLoading: false,
      );
    } catch (e) {
      state = state.copyWith(error: e.toString(), isLoading: false);
    }
  }

  Future<void> retryLoad() async {
    if (state.currentView == GameView.movies && state.currentActor != null) {
      await _loadActorMovies(state.currentActor!);
    } else if (state.currentView == GameView.cast && state.currentMovie != null) {
      await selectMovie(state.currentMovie!);
    } else {
      await startNewGame();
    }
  }

  // ── Select movie ─────────────────────────────────────────────────
  Future<void> selectMovie(Movie movie) async {
    if (state.chainIds.contains(movie.id)) return;

    state = state.copyWith(
      chain: [...state.chain, MovieItem(movie)],
      currentMovie: movie,
      currentView: GameView.cast,
      isLoading: true,
      clearError: true,
    );
    try {
      final res = await _api.getMovieCast(movie.id);
      state = state.copyWith(
        contentItems: res.cast,
        isLoading: false,
      );
    } catch (e) {
      state = state.copyWith(error: e.toString(), isLoading: false);
    }
  }

  // ── Select actor ─────────────────────────────────────────────────
  Future<void> selectActor(Actor actor) async {
    if (state.chainIds.contains(actor.id)) return;
    if (state.degrees >= 7) {
      state = state.copyWith(error: 'Chain too long! Start over.');
      return;
    }

    final newChain = [...state.chain, ActorItem(actor)];
    state = state.copyWith(chain: newChain);

    if (actor.id == state.targetActor?.id) {
      state = state.copyWith(isComplete: true);
      return;
    }

    await _loadActorMovies(actor);
  }

  // ── Submit chain ─────────────────────────────────────────────────
  Future<void> submitChain() async {
    state = state.copyWith(isLoading: true, clearError: true);
    try {
      final result = await _api.completeGame(state.chainIds);
      state = state.copyWith(
        result: result,
        isComplete: true,
        isLoading: false,
      );
    } catch (e) {
      state = state.copyWith(error: e.toString(), isLoading: false);
    }
  }

  // ── Reset game ───────────────────────────────────────────────────
  Future<void> resetGame() async {
    await startNewGame();
  }
}

// ── Provider ─────────────────────────────────────────────────────────
final apiServiceProvider = Provider<ApiService>((ref) => ApiService());

final gameProvider = StateNotifierProvider<GameNotifier, GameState>(
  (ref) => GameNotifier(ref.read(apiServiceProvider)),
);
```

---

## Part 3: Unit Test the Notifier (Optional but Recommended)

```dart
// test/game_notifier_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:mobile/providers/game_provider.dart';

void main() {
  test('initial state is loading=false', () {
    final notifier = GameNotifier(MockApiService());
    expect(notifier.state.isLoading, false);
  });
}
```

---

## Concepts Practiced

- **`copyWith` pattern** — immutable state updates (no mutation of `state` fields directly)
- **`sealed class` switch** in `lastActorInChain`
- **Provider dependency** — `GameNotifier` receives `ApiService` via constructor
- **Chain as `List<ChainItem>`** — list spread `[...state.chain, newItem]` never mutates in place

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `GameState.degrees` returns `chain.length ~/ 2` correctly
- [ ] `GameState.isTargetReached` returns `true` when the last chain item matches `targetActor`
- [ ] Calling `startNewGame()` sets `isLoading: true` then resolves
- [ ] `selectActor` with the target actor sets `isComplete: true` without loading movies

---

## Up Next

Session 8: Home screen — show start and target actors, New Game button.
