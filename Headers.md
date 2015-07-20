Would you like to get access to the request headers? Just add a parameter of the type `Map` and name it `headers`.

```dart
@API(path: 'beers')
class BeerAPI {

    @GET()
    String get(Map headers) {
        headers['X-MyHeader'] = 'header';
    }

}
```