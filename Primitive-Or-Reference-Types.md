# Primitive or reference types?

Given are two functions: One is to change a `list`, the other an `int`:

```dart
void changeList(List<int> list) {
  list.add(1);
}

void changeInt(int i) {
  i++;
}
```

When calling the functions, we notice that `list` has changed after the call, but not `int`:

```dart
void main() {
  var list = <int>[];
  changeList(list);
  print(list); // "[1]"

  var i = 0;
  changeInt(i);
  print(i); // "0"
}
```

One could therefore get the idea that `int` is a primitive data type that is passed directly as a value, as in Java, while `list` is an object type whose reference is copied and passed. But this is not true. Both are object types, and in both cases the reference to the corresponding object is copied and passed to the function.

When the `int` variable (of `changeInt`) is changed, the object it refers to is not changed. The object cannot be changed at all, it is constant. Instead, the variable gets a reference to another object. It goes something like this:

```dart
class MyInt {
  const MyInt(this.value);
  final int value;

  MyInt operator +(int i) => MyInt(value + i);

  @override
  String toString() => value.toString();
}

void change(MyInt i) {
  i++;
  print('changed to $i'); // "changed to 1"
}

void main() {
  var i = const MyInt(0);
  change(i);
  print('i = $i'); // "i = 0"
}
```