# JSON herunterladen mit http

Wenn ich im Browser eingebe:

```
https://jsonplaceholder.typicode.com/posts?_start=0&_limit=2
```

Es erscheint eine Webseite mit Text:

```
[
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
  },
  {
    "userId": 1,
    "id": 2,
    "title": "qui est esse",
    "body": "est rerum tempore vitae\nsequi sint nihil reprehenderit dolor beatae ea dolores neque\nfugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis\nqui aperiam non debitis possimus qui neque nisi nulla"
  }
]
```

Ich möchte daraus die `id`, den `title` und den `body` empfangen und anzeigen.

## Ausführung

Ich hole mir zunächst `http`:

```
dart pub get http
```

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<void> main() async {
  final startIndex = 0;
  final postLimit = 2;
  final httpClient = http.Client();
  final response = await httpClient.get(
    Uri.https(
      'jsonplaceholder.typicode.com',
      '/posts',
      <String, String>{'_start': '$startIndex', '_limit': '$postLimit'},
    ),
  );
  if (response.statusCode == 200) {
    final responseBody = json.decode(response.body) as List;
    for (dynamic json in responseBody) {
      final map = json as Map<String, dynamic>;
      final id = map['id'] as int;
      final title = map['title'] as String;
      final body = map['body'] as String;
      print('id: $id\ntitle: $title\nbody: $body\n');
    }
  }
}
```

Ausgabe:

```
id: 1
title: sunt aut facere repellat provident occaecati excepturi optio reprehenderit
body: quia et suscipit
suscipit recusandae consequuntur expedita et cum
reprehenderit molestiae ut ut quas totam
nostrum rerum est autem sunt rem eveniet architecto

id: 2
title: qui est esse
body: est rerum tempore vitae
sequi sint nihil reprehenderit dolor beatae ea dolores neque
fugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis
qui aperiam non debitis possimus qui neque nisi nulla
```

### Alternative

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

void main() {
  final startIndex = 0;
  final postLimit = 2;
  final httpClient = http.Client();
  httpClient
      .get(
        Uri.https(
          'jsonplaceholder.typicode.com',
          '/posts',
          <String, String>{'_start': '$startIndex', '_limit': '$postLimit'},
        ),
      )
      .then(showContent);
}

void showContent(http.Response response) {
  if (response.statusCode == 200) {
    final responseBody = json.decode(response.body) as List;
    for (Map<String, dynamic> json in responseBody) {
      final id = json['id'] as int;
      final title = json['title'] as String;
      final body = json['body'] as String;
      print('id: $id\ntitle: $title\nbody: $body\n');
    }
  } else {
    throw Exception('error fetching posts');
  }
}
```

Mit den neuen Patterns ginge auch so etwas:

```dart
  if (response.statusCode == 200) {
    if (json.decode(response.body)
        case [
          {
            'id': final int id1,
            'title': final String title1,
            'body': final String body1
          },
          {
            'id': final int id2,
            'title': final String title2,
            'body': final String body2
          }
        ]) { ... }
```