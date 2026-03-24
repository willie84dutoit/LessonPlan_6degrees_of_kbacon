# Phase 6 — Session 2: Dart Fundamentals
**Estimated time: 1.5 hours**

---

## Today's Objective

Learn enough Dart to write the model classes and API service in later sessions.
All exercises use `dart run` from the terminal — no Flutter needed yet.

---

## Part 1: Variables and Types

Dart is strongly typed and null-safe. Create `scratch.dart` anywhere and run
with `dart run scratch.dart`.

```dart
void main() {
  // Explicit types
  String name = 'Kevin Bacon';
  int baconNumber = 0;
  double rating = 8.5;
  bool isActor = true;

  // Type inference
  var title = 'Footloose';   // inferred as String

  // Null safety: a variable cannot be null unless declared with ?
  String? optionalName;      // null by default
  print(optionalName ?? 'unknown'); // null-coalescing operator

  print('$name (Bacon #$baconNumber) — $title');
}
```

---

## Part 2: Functions

```dart
// Named parameters with defaults
String greet({required String name, int bacon = 1}) {
  return '$name has a Bacon number of $bacon';
}

// Arrow syntax (single expression)
int degrees(int chainLength) => chainLength ~/ 2; // integer division

void main() {
  print(greet(name: 'Tom Hanks', bacon: 1));
  print(degrees(6)); // 3
}
```

---

## Part 3: Collections

```dart
void main() {
  // List
  var movies = ['Footloose', 'A Few Good Men', 'Apollo 13'];
  movies.add('Cast Away');
  print(movies.length);       // 4
  print(movies.first);        // Footloose

  // Map
  var actor = {
    'id': 'nm0000102',
    'name': 'Kevin Bacon',
    'bacon_number': 0,
  };
  print(actor['name']);

  // Transformations
  var upper = movies.map((m) => m.toUpperCase()).toList();
  var long  = movies.where((m) => m.length > 8).toList();
  print(upper);
  print(long);
}
```

---

## Part 4: Null Safety in Detail

```dart
void printLength(String? s) {
  // Option 1: null check
  if (s != null) {
    print(s.length);
  }

  // Option 2: null-aware access
  print(s?.length);          // prints null if s is null

  // Option 3: non-null assertion (crashes if null — avoid unless certain)
  // print(s!.length);

  // Option 4: provide default
  print(s?.length ?? 0);
}

void main() {
  printLength('hello');  // 5
  printLength(null);     // null, then 0
}
```

---

## Part 5: `async` / `await`

```dart
import 'dart:async';

Future<String> fetchActorName(String id) async {
  // Simulate network delay
  await Future.delayed(const Duration(milliseconds: 300));
  if (id == 'nm0000102') return 'Kevin Bacon';
  throw Exception('Actor not found: $id');
}

void main() async {
  // await pauses until the Future completes
  try {
    final name = await fetchActorName('nm0000102');
    print(name); // Kevin Bacon
  } catch (e) {
    print('Error: $e');
  }
}
```

---

## Part 6: Classes

```dart
class Actor {
  final String id;
  final String name;
  final int? baconNumber;

  // Constructor with named parameters
  const Actor({
    required this.id,
    required this.name,
    this.baconNumber,
  });

  // Factory constructor — build from JSON map
  factory Actor.fromJson(Map<String, dynamic> json) {
    return Actor(
      id: json['id'] as String,
      name: json['name'] as String,
      baconNumber: json['bacon_number'] as int?,
    );
  }

  // Convert to JSON map
  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    if (baconNumber != null) 'bacon_number': baconNumber,
  };

  @override
  String toString() => 'Actor($id, $name, #$baconNumber)';
}

void main() {
  final raw = {'id': 'nm0000102', 'name': 'Kevin Bacon', 'bacon_number': 0};
  final actor = Actor.fromJson(raw);
  print(actor);
  print(actor.toJson());
}
```

---

## Part 7: Dart vs Python Quick Reference

| Python | Dart |
|--------|------|
| `def foo(a, b=2):` | `void foo(int a, {int b = 2}) {}` |
| `async def f():` | `Future<void> f() async {}` |
| `await asyncio.sleep(1)` | `await Future.delayed(Duration(seconds: 1))` |
| `d.get('key')` | `map['key']` (returns `null` if missing) |
| `[x for x in list if x > 0]` | `list.where((x) => x > 0).toList()` |
| `f-string: f"hello {name}"` | `'hello $name'` |
| `None` | `null` |
| `Optional[str]` | `String?` |

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] All 6 code snippets above run without errors using `dart run`
- [ ] You can explain the difference between `String` and `String?`
- [ ] You can write a `factory Actor.fromJson()` constructor from memory
- [ ] You understand `async/await` and can handle errors with `try/catch`

---

## Up Next

Session 3: Widgets and layouts — building screens with `Column`, `Row`, `ListView`.
