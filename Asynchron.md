# Asynchron

## 1: Gleichzeitig auf- und abwärts zählen

Schreibe zwei Schleifen, die beide «gleichzeitig» laufen sollen: Die eine zählt von 1 bis 3 aufwärts, die andere von -1 bis -3 abwärts.

### Ausführung

```dart
Future<void> countUpwards() async {
  for (var i = 1; i < 4; ++i) {
    await Future.delayed(Duration(milliseconds: 1));
    print(i);
  }
}

Future<void> countDownwards() async {
  for (var i = -1; i > -4; --i) {
    await Future.delayed(Duration(milliseconds: 1));
    print(i);
  }
}

void main() {
  countUpwards();
  countDownwards();
}
```

Ausgabe:

```
1
-1
2
-2
3
-3
```

## 2: Isolates

### Ausführung

```dart
import 'dart:isolate';

Future<String> calculate() async {
  final p = ReceivePort();
  await Isolate.spawn(answerUltimateQuestion, p.sendPort);
  print('Isolate spawned');
  final answer = await p.first as String;
  return answer;
}

Future<void> answerUltimateQuestion(SendPort p) async {
  await Future.delayed(Duration(seconds: 2)); // 7.5 million years
  print("Still in 'answerUltimateQuestion'");
  final answer = '42';
  Isolate.exit(p, answer);
}

void main() async {
  final answer = await calculate();
  print('The answer is $answer');
}
```

Ausgabe:

```
Isolate spawned
Still in 'answerUltimateQuestion'
The answer is 42
```

### Anmerkungen