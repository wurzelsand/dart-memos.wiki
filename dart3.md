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

[dart.dev/language/patterns](https://dart.dev/language/patterns)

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

## Case Pattern with Classes

```dart
class SomeClass {
  SomeClass(this.value);

  final String? value;
}

void main() {
  final obj = SomeClass("Hello");

  switch (obj) {
    case SomeClass(:final value?):
      print('✅ value = "$value"');
      break;
    // Pattern matching without extracting the value:
    case SomeClass(value: == null):
      print('❌');
      break;
  }

  // Alternative using 'if':
  if (obj case SomeClass(:final value?)) {
    print('✅ value = "$value"');
  } else if (obj case SomeClass(value: == null)) {
    print('❌');
  }
}
```

* Note:
    ```dart
    (:final value?)
    ```

    is the shorthand for:

    ```dart
    (value: final value?)
    ```

## Destructuring

```dart
List<Map<String, Object>> dogs = [
  {'id': 0, 'name': 'Bello', 'age': 3},
  {'id': 1, 'name': 'Schnuffi', 'age': 2},
  {'age': 10, 'id': 8, 'name': 'Beethoven'}, // okay
];

switch (dogs[0]) {
  case {'id': int id, 'name': String name, 'age': int age}:
    print('$id, $name, $age');
}

for (final {
      'id': id as int,
      'name': name as String,
      'age': age as int,
    } in dogs) {
  print('$name of age $age has the id $id.');
}
```