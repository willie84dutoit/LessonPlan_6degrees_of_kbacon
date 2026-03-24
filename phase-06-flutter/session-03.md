# Phase 6 — Session 3: Widgets + Layouts
**Estimated time: 1 hour**

---

## Today's Objective

Understand how Flutter builds UIs purely from widgets. Build a static
actor-card layout to practise `Column`, `Row`, `Container`, `Text`,
`Padding`, and `ListView`.

---

## Part 1: Everything Is a Widget

In Flutter there are no HTML elements, no CSS files. Every UI element — a
button, a row, even padding — is a Dart object that extends `Widget`.

The tree for a game card looks like:

```
Scaffold
└── ListView
    └── Padding (all: 16)
        └── Column
            ├── Text("Kevin Bacon's Movies")
            ├── SizedBox(height: 12)
            └── [MovieCard, MovieCard, ...]
```

---

## Part 2: Build a Static Card

Replace `lib/main.dart` temporarily (restore after this exercise):

```dart
import 'package:flutter/material.dart';

void main() => runApp(const LayoutDemo());

class LayoutDemo extends StatelessWidget {
  const LayoutDemo({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: const Color(0xFF0D1117),
      ),
      home: Scaffold(
        appBar: AppBar(
          title: const Text('Layout Demo'),
          backgroundColor: const Color(0xFF0D1117),
        ),
        body: const ActorCardDemo(),
      ),
    );
  }
}

class ActorCardDemo extends StatelessWidget {
  const ActorCardDemo({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      padding: const EdgeInsets.all(16),
      children: const [
        MovieCard(title: 'Footloose', year: 1984, baconDegrees: 1),
        SizedBox(height: 8),
        MovieCard(title: 'A Few Good Men', year: 1992, baconDegrees: 1),
        SizedBox(height: 8),
        MovieCard(title: 'Apollo 13', year: 1995, baconDegrees: 1),
      ],
    );
  }
}

class MovieCard extends StatelessWidget {
  final String title;
  final int year;
  final int baconDegrees;

  const MovieCard({
    super.key,
    required this.title,
    required this.year,
    required this.baconDegrees,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
      decoration: BoxDecoration(
        color: const Color(0xFF1A202C),
        borderRadius: BorderRadius.circular(8),
        border: Border.all(color: const Color(0xFF2D3748)),
      ),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          // Left: title + year
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  title,
                  style: const TextStyle(
                    fontWeight: FontWeight.w700,
                    fontSize: 15,
                    color: Color(0xFFE2E8F0),
                  ),
                  overflow: TextOverflow.ellipsis,
                ),
                const SizedBox(height: 2),
                Text(
                  '$year',
                  style: const TextStyle(
                    fontSize: 12,
                    color: Color(0xFF718096),
                  ),
                ),
              ],
            ),
          ),
          // Right: badge
          Container(
            padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
            decoration: BoxDecoration(
              color: const Color(0xFF2B6CB0),
              borderRadius: BorderRadius.circular(999),
            ),
            child: Text(
              '$baconDegrees°',
              style: const TextStyle(
                fontSize: 12,
                color: Color(0xFFBEE3F8),
                fontWeight: FontWeight.w600,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

Run with `flutter run` and verify three cards appear.

---

## Part 3: Layout Widgets Reference

| Widget | HTML/CSS equivalent | Common properties |
|--------|--------------------|-------------------|
| `Container` | `div` | `padding`, `margin`, `color`, `decoration` |
| `Padding` | `padding: X` | `padding: EdgeInsets.all(16)` |
| `Column` | flexbox column | `mainAxisAlignment`, `crossAxisAlignment`, `children` |
| `Row` | flexbox row | same as Column |
| `Expanded` | `flex: 1` | wraps child inside Row/Column |
| `SizedBox` | `margin` / `height` | `height`, `width` |
| `Text` | `<p>` | `style: TextStyle(...)`, `overflow` |
| `ListView` | `<ul>` / `overflow-y: scroll` | `padding`, `children` |
| `GridView.count` | CSS Grid | `crossAxisCount`, `children` |

---

## Part 4: Responsive Columns with `GridView.builder`

Replace the `ListView` in `ActorCardDemo` with a two-column grid:

```dart
GridView.builder(
  padding: const EdgeInsets.all(16),
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    crossAxisSpacing: 8,
    mainAxisSpacing: 8,
    childAspectRatio: 2.8,
  ),
  itemCount: 6,
  itemBuilder: (context, index) => MovieCard(
    title: 'Movie ${index + 1}',
    year: 2000 + index,
    baconDegrees: 1,
  ),
)
```

---

## Concepts Practiced

- **Composition over inheritance** — complex layouts are built by _nesting_ widgets
- **`const` constructors** — widgets with `const` are cached and never rebuilt
- **`Expanded`** — takes all remaining space in a `Row` or `Column`
- **`BoxDecoration`** — replaces CSS border + border-radius + background
- **`overflow: TextOverflow.ellipsis`** — equivalent of CSS `text-overflow: ellipsis`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] The `MovieCard` widget renders with correct title, year, and badge
- [ ] Cards are scrollable in a `ListView`
- [ ] You can switch to `GridView.builder` and see a two-column grid
- [ ] You can explain the difference between `Column` and `Row`

---

## Up Next

Session 4: Stateful widgets — making cards respond to taps.
