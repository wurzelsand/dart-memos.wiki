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
    // next line means: color.name == 'red'
    Color(name: 'red') => 'red like the fire',
    Color(name: 'green') => 'green like the forest',
    Color(name: 'blue') => 'blue like the ocean',
    Color(name: final colorName) => '$colorName like ???',
  };
  print(description); // 'green like the forest'
}
```

* `Color(name: 'red')` is calling the getter, not constructor!

## Case Pattern

```dart
void main() {
  final json = {
    'name': 'image.jpg',
    'size': {
      'width': 800,
      'height': 600,
    },
  };
  
  if (json
      case {
        'name': String name,
        'size': {
          'width': int width,
          'height': int height,
        },
      }) {
    print('$name: $width x $height'); // 'image.jpg: 800 x 600'
  }
}
```