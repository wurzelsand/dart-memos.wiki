# Nullable

## Convert Nullables

Muss ich Nullables umwandeln, wenn eine Funktion keine Nullables als Parameter akzeptiert?

### Ausführung

Wenn das Nullable eine Instanzvariable ist schon. Eine lokale Variable braucht dies nicht.

```dart
int sqr(int x) => x * x;

void printSquare(int? value) {
  if (value != null) {
    print(sqr(value)); // #1 Okay: value is not nullable in this scope
  }
}

class MaybeNull {
  int? value = 9;

  void printSquare() {
    if (value != null) {
      print(sqr(value)); // #2 Error: value is still nullable
    }
  }
}
```

### Anmerkungen

1. Nach der Überprüfung ist `value` nicht mehr *nullable*.

    Auch das funktioniert:

    ```dart
    void printSquare(int? value) {
      if (value == null) {
        return;
      }
      print(sqr(value)); // #1 Okay: value is not nullable any more
    }
    ```

2. Trotz der Überprüfung ist `value` nach wie vor *nullable*. Man könnte aber eine lokale Variable benutzen:

    ```dart
    void printSquare() {
      if (value != null) {
        int value_ = value!;
        print(sqr(value_));
      }
    }
    ```