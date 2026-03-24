# Phase 6 — Session 5: Models + JSON
**Estimated time: 45 minutes**

---

## Today's Objective

Write the Dart model classes that mirror the JSON responses from the Go API.
These models will be used by the API service and the Riverpod providers.

---

## Part 1: Review the API Responses

The Go API returns these JSON shapes (from Phase 3):

**`GET /api/game/start`**
```json
{
  "start_actor": { "id": "nm0000102", "name": "Kevin Bacon", "bacon_number": 0 },
  "target_actor": { "id": "nm0000158", "name": "Tom Cruise", "bacon_number": 1 }
}
```

**`GET /api/actor/:id/movies`**
```json
{
  "actor": { "id": "nm0000102", "name": "Kevin Bacon", "bacon_number": 0 },
  "movies": [
    { "id": "tt0087277", "title": "Footloose", "year": 1984 }
  ]
}
```

**`GET /api/movie/:id/cast`**
```json
{
  "movie": { "id": "tt0087277", "title": "Footloose", "year": 1984 },
  "cast": [
    { "id": "nm0000102", "name": "Kevin Bacon", "bacon_number": 0 }
  ]
}
```

**`POST /api/game/complete`**
```json
{ "valid": true, "degrees": 2 }
// or
{ "valid": false, "reason": "Actor nm0000158 did not appear in movie tt0087277" }
```

---

## Part 2: `lib/models/actor.dart`

```dart
class Actor {
  final String id;
  final String name;
  final int? baconNumber;

  const Actor({
    required this.id,
    required this.name,
    this.baconNumber,
  });

  factory Actor.fromJson(Map<String, dynamic> json) {
    return Actor(
      id: json['id'] as String,
      name: json['name'] as String,
      baconNumber: json['bacon_number'] as int?,
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    if (baconNumber != null) 'bacon_number': baconNumber,
  };

  @override
  String toString() => 'Actor($id, $name)';

  @override
  bool operator ==(Object other) =>
    other is Actor && other.id == id;

  @override
  int get hashCode => id.hashCode;
}
```

---

## Part 3: `lib/models/movie.dart`

```dart
class Movie {
  final String id;
  final String title;
  final int? year;

  const Movie({
    required this.id,
    required this.title,
    this.year,
  });

  factory Movie.fromJson(Map<String, dynamic> json) {
    return Movie(
      id: json['id'] as String,
      title: json['title'] as String,
      year: json['year'] as int?,
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'title': title,
    if (year != null) 'year': year,
  };

  @override
  String toString() => 'Movie($id, $title)';

  @override
  bool operator ==(Object other) =>
    other is Movie && other.id == id;

  @override
  int get hashCode => id.hashCode;
}
```

---

## Part 4: Sealed `ChainItem` (Actor or Movie)

The game chain alternates Actor → Movie → Actor → Movie. A `sealed class`
lets you model this as one type with two variants:

```dart
// lib/models/chain_item.dart

sealed class ChainItem {
  String get id;
  String get displayName;
  bool get isActor;
}

class ActorItem extends ChainItem {
  final Actor actor;
  const ActorItem(this.actor);

  @override String get id => actor.id;
  @override String get displayName => actor.name;
  @override bool get isActor => true;
}

class MovieItem extends ChainItem {
  final Movie movie;
  const MovieItem(this.movie);

  @override String get id => movie.id;
  @override String get displayName => movie.title;
  @override bool get isActor => false;
}
```

Usage in the chain bar widget later:

```dart
for (final item in chain) {
  final color = item.isActor ? Colors.blue : Colors.green;
  // ...
}
```

---

## Part 5: Response Wrapper Models

Add to `lib/models/api_responses.dart`:

```dart
import 'actor.dart';
import 'movie.dart';

class StartGameResponse {
  final Actor startActor;
  final Actor targetActor;

  const StartGameResponse({required this.startActor, required this.targetActor});

  factory StartGameResponse.fromJson(Map<String, dynamic> json) =>
    StartGameResponse(
      startActor: Actor.fromJson(json['start_actor'] as Map<String, dynamic>),
      targetActor: Actor.fromJson(json['target_actor'] as Map<String, dynamic>),
    );
}

class ActorMoviesResponse {
  final Actor actor;
  final List<Movie> movies;

  const ActorMoviesResponse({required this.actor, required this.movies});

  factory ActorMoviesResponse.fromJson(Map<String, dynamic> json) =>
    ActorMoviesResponse(
      actor: Actor.fromJson(json['actor'] as Map<String, dynamic>),
      movies: (json['movies'] as List<dynamic>)
          .map((m) => Movie.fromJson(m as Map<String, dynamic>))
          .toList(),
    );
}

class MovieCastResponse {
  final Movie movie;
  final List<Actor> cast;

  const MovieCastResponse({required this.movie, required this.cast});

  factory MovieCastResponse.fromJson(Map<String, dynamic> json) =>
    MovieCastResponse(
      movie: Movie.fromJson(json['movie'] as Map<String, dynamic>),
      cast: (json['cast'] as List<dynamic>)
          .map((a) => Actor.fromJson(a as Map<String, dynamic>))
          .toList(),
    );
}

class GameResult {
  final bool valid;
  final int? degrees;
  final String? reason;

  const GameResult({required this.valid, this.degrees, this.reason});

  factory GameResult.fromJson(Map<String, dynamic> json) =>
    GameResult(
      valid: json['valid'] as bool,
      degrees: json['degrees'] as int?,
      reason: json['reason'] as String?,
    );
}
```

---

## Concepts Practiced

- **`factory` constructor** — creates instances from JSON without calling `new`
- **`sealed class`** — exhaustive pattern matching; compiler errors if a case is missed
- **`operator ==` + `hashCode`** — allows `list.contains(actor)` to work correctly
- **Mapping a JSON array** — `(json['movies'] as List).map(...).toList()`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] All model files are created and compile with `flutter build apk --debug`
- [ ] You can create an `Actor` from a JSON map: `Actor.fromJson({'id':'nm0000102','name':'Kevin Bacon'})`
- [ ] `StartGameResponse.fromJson` correctly parses the nested `start_actor` object
- [ ] `sealed class ChainItem` lets you differentiate actors from movies without casting

---

## Up Next

Session 6: HTTP + Riverpod basics — fetching data from the Go API.
