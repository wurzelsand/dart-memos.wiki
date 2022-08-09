# == Operator

Ich möchte `==` überschreiben, damit

```dart
void main() {
  final p1 = Person('Max', 'Mustermann');
  final p2 = Person('Max', 'Mustermann');

  print('p1 == p2: ${p1 == p2}, identical(p1, p2): ${identical(p1, p2)}');
}
```

Ausgabe:

```
p1 == p2: true, identical(p1, p2): false
```

### Ausführung

```dart
class Person {
  const Person(this.forename, this.surname);

  final String forename;
  final String surname;

  @override
  bool operator ==(Object other) =>
      other is Person &&
          other.runtimeType == runtimeType &&
          other.forename == forename &&
          other.surname == surname;

  @override
  int get hashCode => Object.hash(forename, surname);
}

void main() {
  final p1 = Person('Max', 'Mustermann');
  final p2 = Person('Max', 'Mustermann');

  print('p1 == p2: ${p1 == p2}, identical(p1, p2): ${identical(p1, p2)}');
}
```

### Anmerkungen

* [Equatable](https://pub.dev/packages/equatable)