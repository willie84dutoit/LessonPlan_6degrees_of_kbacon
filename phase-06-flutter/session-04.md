# Phase 6 — Session 4: Stateful Widgets + State
**Estimated time: 1 hour**

---

## Today's Objective

Understand the difference between `StatelessWidget` and `StatefulWidget`,
then build a tappable card that changes appearance when selected — a
direct preview of the in-game movie/actor cards.

---

## Part 1: Stateless vs Stateful

| | `StatelessWidget` | `StatefulWidget` |
|--|---|---|
| When to use | Data only flows *in* via constructor | Widget needs to change after first render |
| Mutable state | ❌ Not allowed | ✅ Lives in `State` object |
| Rebuild trigger | Parent rebuilds | `setState(() { ... })` |
| Example | `Text`, `Icon`, `MovieCard` | Toggle button, counter, form field |

> **Rule of thumb:** start with `StatelessWidget`. Add state only when you need to mutate something locally.

---

## Part 2: The `StatefulWidget` Pattern

```dart
class SelectableCard extends StatefulWidget {
  final String label;
  const SelectableCard({super.key, required this.label});

  @override
  State<SelectableCard> createState() => _SelectableCardState();
}

class _SelectableCardState extends State<SelectableCard> {
  bool _selected = false;

  void _toggle() {
    setState(() {
      _selected = !_selected;
    });
  }

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: _toggle,
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 150),
        padding: const EdgeInsets.all(16),
        decoration: BoxDecoration(
          color: _selected ? const Color(0xFF276749) : const Color(0xFF1A202C),
          borderRadius: BorderRadius.circular(8),
          border: Border.all(
            color: _selected ? const Color(0xFF68D391) : const Color(0xFF2D3748),
            width: 1.5,
          ),
        ),
        child: Text(
          widget.label,                     // access props via `widget.`
          style: const TextStyle(fontWeight: FontWeight.w600),
        ),
      ),
    );
  }
}
```

---

## Part 3: `AnimatedContainer`

`AnimatedContainer` is a `Container` that automatically lerps (interpolates)
its properties when they change inside `setState`. This gives the visual
feedback on tap without needing an explicit animation controller.

```dart
// In SelectableCard — try changing the duration:
duration: const Duration(milliseconds: 200),
curve: Curves.easeInOut,
```

---

## Part 4: `InkWell` vs `GestureDetector`

| | `GestureDetector` | `InkWell` |
|--|---|---|
| Ink ripple | ❌ | ✅ |
| Context | Anywhere | Must be inside `Material` |
| Preferred for cards | ✅ Use `InkWell` inside `Material` | Standard Material practice |

Refactor the card to use `InkWell`:

```dart
Material(
  color: Colors.transparent,
  borderRadius: BorderRadius.circular(8),
  child: InkWell(
    onTap: _toggle,
    borderRadius: BorderRadius.circular(8),
    child: AnimatedContainer(
      // ...same as before
    ),
  ),
)
```

---

## Part 5: Lifting State Up

When two sibling widgets need to share state, move the state to the parent:

```dart
class CardContainer extends StatefulWidget {
  const CardContainer({super.key});
  @override
  State<CardContainer> createState() => _CardContainerState();
}

class _CardContainerState extends State<CardContainer> {
  String? _selectedLabel;

  @override
  Widget build(BuildContext context) {
    final labels = ['Footloose', 'Apollo 13', 'A Few Good Men'];
    return Column(
      children: labels.map((label) {
        return Padding(
          padding: const EdgeInsets.symmetric(vertical: 4),
          child: SelectableCardLifted(
            label: label,
            isSelected: _selectedLabel == label,
            onTap: () => setState(() => _selectedLabel = label),
          ),
        );
      }).toList(),
    );
  }
}

class SelectableCardLifted extends StatelessWidget {
  final String label;
  final bool isSelected;
  final VoidCallback onTap;

  const SelectableCardLifted({
    super.key,
    required this.label,
    required this.isSelected,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    // ...same AnimatedContainer, but uses isSelected instead of _selected
  }
}
```

> This is exactly the pattern you'll use in the game: the provider holds the
> selected movie, and each card widget just reads `isSelected` from it.

---

## Concepts Practiced

- **`StatefulWidget` + `State` pair** — the two-class pattern
- **`setState(() {})` rebuild cycle** — triggers `build()` on the `State` object
- **`widget.` prefix** — accessing `StatefulWidget` properties from `State`
- **`AnimatedContainer`** — implicit animation on property change
- **Lifting state up** — putting shared state in the nearest common ancestor

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `SelectableCard` toggles between green (selected) and dark (unselected) on tap
- [ ] The `AnimatedContainer` transition is visible and smooth
- [ ] The lifted-state version ensures only one card is selected at a time
- [ ] You can explain why state was "lifted up" to the parent

---

## Up Next

Session 5: Dart model classes with JSON — `Actor`, `Movie`, `GameState`.
