# Asynchron

## 1: Gleichzeitig auf- und abwärts zählen

Schreibe zwei Schleifen, die beide «gleichzeitig» laufen sollen: Die eine zählt von 1 bis 3 aufwärts, die andere von -1 bis -3 abwärts.

### Ausführung

```dart
Future<void> countUpwards() async { // or just `void`
  for (var i = 1; i < 4; ++i) {
    await Future.delayed(Duration(milliseconds: 1));
    print(i);
  }
}

Future<void> countDownwards() async { // or just `void`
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

### Anmerkungen

* `async` ermöglicht `await`.
  
* `Future<void>` ermöglicht es dem Aufrufer mit `await` auf die Beendigung der Funktion zu warten. `void` ist hier aber auch möglich, da der Aufrufer in der Funktion `main` nicht auf die Beendigung der Funktion warten möchte.

## 2: Isolates

Ich möchte die Lösung der ultimativen Frage simulieren. Die Berechnung erfolgt über die Funktion `answerUltimateQuestion(SendPort p)`. Den `SendPort` erhält `answerUltimateQuestion` von der Funktion `calculate`, die die Aufgabe hat, einen `ReceivePort` zu erstellen, dessen `sendPort` in einem `Isolate` an `answerUltimateQuestion` zu übergeben und schließlich auf das Ergebnis des `ReceivePorts` zu warten.

### Ausführung

```dart
import 'dart:isolate';

Future<String> calculate() async {
  final p = ReceivePort();
  await Isolate.spawn(answerUltimateQuestion, p.sendPort); // #1
  print('Isolate spawned');
  final answer = await p.first as String; // #2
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

1. Dieses `await` wartet nur auf das Beenden der `spawn`-Methode, nicht auf das Ende von `answerUltimateQuestion`.

2. Hier wird nicht auf das Beenden einer Funktion gewartet, sondern darauf, dass `p.first` einen Wert hat. `ReceivePort` ist ein non-broadcast Stream. Das bedeutet, dass Botschaften gesammelt werden bis ein Listener registriert ist. Dieser ist dann der einzige Listener, der Botschaften empfangen kann. Der Stream kann aber auch in ein Broadcast-Stream umgewandelt werden.

In der Flutter kann man die bequemere 'compute'-Funktion aus 'package:flutter/foundation.dart' benutzen:

```dart
import 'package:flutter/foundation.dart';
...

/// Führt eine rechenintensive Operation aus, um die CPU zu blockieren.
///
/// Diese Methode MUSS eine Top-Level-Funktion oder eine statische Methode sein,
/// damit sie von `compute` in einem separaten Isolate ausgeführt werden kann.
static Future<int> calculateInt(Object? _) async {
  const calculationDuration = Duration(seconds: 2);

  final stopwatch = Stopwatch()..start();
  while (stopwatch.elapsed < calculationDuration) {
    // Diese "Busy-Wait"-Schleife blockiert den Thread aktiv.
  }

  // Gibt einen zufälligen Wert zurück, um zu zeigen, dass etwas passiert ist.
  return DateTime.now().millisecond;
}
...

  ElevatedButton(
    onPressed: () async {
      final int result  = await compute(calculateInt, null);
      setState(() {
        _value = result;
      });
    },
    child: const Text('Calculate async (with Isolate)'),
  ),
```

## 3: `await` oder `then`

Gegeben sind zwei Funktionen:

```dart
Future<int> twoTimes(int number) async {
  await Future.delayed(Duration(milliseconds: 100));
  return 2 * number;
}

Future<int> threeTimes(int number) async {
  await Future.delayed(Duration(milliseconds: 100));
  return 3 * number;
}
```

Die eine Funktion verdoppelt also einen Wert nach 100 Millisekunden, die andere verdreifacht einen Wert. Ich möchte die Zahl `5` verdoppeln und das Ergebnis anschließend verdreifachen.

### Ausführung 1

```dart
void main() async {
  var result = await twoTimes(5);
  result = await threeTimes(result);
  print(result);
}
```

### Ausführung 2

```dart
void main() {
  twoTimes(5).then((value1) {
    threeTimes(value1).then((value2) {
      print(value2);
    });
  });
}
```

Oder übersichtlicher:

```dart
void main() {
  twoTimes(5).then(threeTimes).then(print);
}
```

## 4: Counter als Stream

Gegeben sei ein Stream der im Sekundenabstand von 0 bis 3 zählt:

```dart
final counter = Stream<int>.periodic(Duration(seconds: 1), (x) => x).take(4);
```

Welche Möglichkeiten gibt es, diese Zahlen einzulesen und auszugeben?

### Ausführung

1. `forEach` 
    ```dart
    void main() {
      counter.forEach(print);
    }
    ```

2. `await for`
    ```dart
    void main() async {
      await for (final i in counter) {
        print(i);
      }
    }
    ```

3. `listen`
    ```dart
    void main() {
      counter.listen((i) {
        print(i);
      });
    }
    ```

## 5: Datei als Stream einlesen

Gegeben sei die Textdatei *quote.txt*:

```
A thing is not necessarily true
because a man dies for it.
Oscar Wilde
```

Ausgegeben werden soll:

```
31 characters: A thing is not necessarily true
26 characters: because a man dies for it.
11 characters: Oscar Wilde
file is now closed
```

Schreibe zwei Funktionen: `readFileAwaitFor` und `readFileStreamApi`. Die eine soll mit der `await for`-Schleife und die andere mit der  Stream-API implementiert sein.

### Ausführung

```dart
import 'dart:convert';
import 'dart:io';

Future<void> readFileAwaitFor() async {
  var config = File('quote.txt');
  Stream<List<int>> inputStream = config.openRead();

  var lines = inputStream
      .transform(utf8.decoder)
      .transform(const LineSplitter());
  try {
    await for (final line in lines) {
      print('${line.length} characters: $line');
    }
    print('file is now closed');
  } catch (e) {
    print(e);
  }
}

Future<void> readFileStreamApi() async {
  var config = File('quote.txt');
  Stream<List<int>> inputStream = config.openRead();

  inputStream
      .transform(utf8.decoder)
      .transform(const LineSplitter())
      .listen((String line) {
        print('${line.length} characters: $line');
        }, onDone: () {
        print('file is now closed');
        }, onError: (e) {
        print(e);
      });
}

void main() async {
  await readFileAwaitFor();
  await readFileStreamApi();
}
```

## 6: StreamController als PassThroughSubject

Ich möchte über einen `StreamController` Daten an dessen `Stream` verschicken. Im Abstand einer halben Sekunde verschicke ich die Zahlen zwischen 0 und 4 über einen `StreamController` (wie ein `PassThroughSubject` in Swifts Combine-Framework) und höre dessen `Stream` ab.

### Ausführung

```dart
import 'dart:async';

void main() {
  final passThroughSubject = StreamController<int>();
  passThroughSubject.stream.listen((event) => print(event));
  Stream.periodic(Duration(milliseconds: 500), (i) => passThroughSubject.add(i))
      .take(5)
      .listen((_) {});
}
```

Ausgabe:

```
0
1
2
3
4
```

## 7: Counter mit `yield`

Schreibe einen Counter, der in Sekundenschritten von 1 aufwärts zählt. Der Counter soll von außerhalb nach 3,5 Sekunden abgebrochen werden.

### Ausführung

```dart
Stream<int> timedCounter(Duration interval, [int? maxCount]) async* {
  int i = 1;
  while (true) {
    await Future.delayed(interval);
    print('(about to yield $i)');
    yield i++;
    if (i == maxCount) break;
  }
}

void main() {
  var subscription = timedCounter(Duration(seconds: 1)).listen((event) {
    print('$event received');
  }, onDone: () {
    print('finished');
  });
  Future.delayed(Duration(seconds: 3, milliseconds: 500), () {
    print('cancel');
    subscription.cancel();
  });
}
```

Ausgabe:

```
(about to yield 1)
1 received
(about to yield 2)
2 received
(about to yield 3)
3 received
cancel
(about to yield 4)
```

### Anmerkungen

* Der Counter wird abgebrochen, ohne dass dieser noch `4` sendet. Der Counter wird also nicht sofort nach 3,5 Sekunden abrupt beendet sondern erst beim nächsten `yield`. `yield` sendet aber keinen Wert mehr. Außerdem wird, da die Funktion nicht regulär beendet wurde, nicht die `onDone`-Funktion (Ausgabe: `finished`) aufgerufen.

## 8: Counter mit eigenem `StreamController`

Schreibe einen Stream-Counter ohne `async*`. Er soll sofort nach der *Subscription* mit `1` starten und Pausen berücksichtigen.

### Ausführung

```dart
import 'dart:async';

Stream<int> timedCounter(Duration interval, {int? maxCount}) {
  late StreamController<int> controller;
  Timer? timer;
  int counter = 0;

  void tick(_) { // void tick(Timer _)
    counter++;
    controller.add(counter); // Ask stream to send counter values as event.
    if (counter == maxCount) {
      timer?.cancel();
      controller.close(); // Ask stream to shut down and tell listeners.
    }
  }

  void startTimer() {
    tick(null); // publish value immediately
    timer = Timer.periodic(interval, tick);
  }

  void stopTimer() {
    timer?.cancel();
    timer = null;
  }

  controller = StreamController<int>(
      onListen: startTimer,
      onPause: stopTimer,
      onResume: startTimer,
      onCancel: stopTimer);

  return controller.stream;
}

void main() async {
  print('start');
  var subscription = timedCounter(Duration(seconds: 1), maxCount: 100)
      .listen((event) => print(event));
  await Future.delayed(Duration(seconds: 3), () => print('pause...'));
  subscription.pause();
  await Future.delayed(Duration(seconds: 2), () => print('resume...'));
  subscription.resume();
  await Future.delayed(Duration(seconds: 4), () => print('cancel...'));
  subscription.cancel();
}
```

Ausgabe:

```
start
1
2
3
4
pause...
resume...
5
6
7
8
cancel...
```

### Anmerkungen

* Einen Stream mit einem `StreamController` zu bilden, soll fehleranfällig sein. Besser geht es mit `async*` und `yield`: Pausen und Abbrüche werden automatisch richtig behandelt.
