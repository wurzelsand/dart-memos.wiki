# Hello Command Line

Ich schreibe ein Programm für die Kommandozeile, das mich nach meinem Namen fragt und mich anschließend grüßt. Kompiliere es zu einer ausführbaren Datei.

## Ausführung

```dart
import 'dart:io';

void main() {
  print('What is your name?');
  final line = stdin.readLineSync();
  print('Hello ${line ?? 'unknown person'}!');
}
```

Kompilieren:

```
dart compile exe hello.dart -o hello
```