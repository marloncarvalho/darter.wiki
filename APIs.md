The `@API` annotation is a class-level annotation and informs Darter that this class has methods responsible to handle routes. You can't pass an object that is an instance of a class without this annotation to Darter because it will throw an exception complaining about it.

```dart
@API(path: 'beers')
class MyAPI {}
```

The class above creates a route `http://localhost:8080/beers`. Afterward, you should create methods responsible to handle each route you want.