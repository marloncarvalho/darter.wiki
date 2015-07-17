In the case where you want to access the request headers, you must add a parameter of the type `Map` and name it `headers`. It's a convention.

```dart
@API(path: 'beers')
class BeerAPI {

    @GET()
    String get(Map headers) {
    }

}
```