# Dart 3

## `switch`

```dart
enum Color {
  red,
  green,
  blue;

  // has to be a getter, not method:
  String get name => switch (this) {
        Color.red => 'red',
        Color.green => 'green',
        Color.blue => 'blue',
      };
}

void main() {
  final color = Color.green;
  final description = switch (color) {
    // color.name == 'red':
    Color(name: 'red') => 'red like the fire',
    Color(name: 'green') => 'green like the forest',
    Color(name: 'blue') => 'blue like the ocean',
    Color(name: final colorName) => '$colorName like ???',
  };
  print(description); // 'green like the forest'
}
```

* `Color(name: 'red')` is calling the getter, not constructor!