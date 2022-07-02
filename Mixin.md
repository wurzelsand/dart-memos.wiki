# Mixin

Ein *Person* soll durch *Dangerous* ein *Agent* ergeben.

### Ausführung

```dart
class Person {
  const Person({required this.forename, required this.surname});

  final String forename;
  final String surname;
}

mixin Dangerous { // #1
  String weapon = '';
}

class Agent extends Person with Dangerous {
  Agent(
      {required super.forename,
      required super.surname,
      required String weapon}) {
    this.weapon = weapon;
  }

  void threaten() {
    print('$forename $surname takes his $weapon.');
  }
}

void main() {
  final james = Agent(forename: 'James', surname: 'Bond', weapon: 'gun');
  james.threaten(); // "James Bond takes his gun."
}
```

### Anmerkungen

1. Soll nur *Person* durch das *Mixin* erweitert werden können:
    ```dart
    mixin Dangerous on Person {...}
    ```