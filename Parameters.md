Assume that a request has been made to this URI `http://yourdomain.com/beers/1/comments?author=name&tags=ipa`. How's it possible to  access all path and query parameters in this URI? Lets see it in action.

```dart
@API(path: 'beers')
class BeerAPI {

    @GET(path: ':id/comments')
    String get(Map pathParams, Map queryParams) {
        return "PathParam: ${pathParams['id']} - QueryParams: ${queryParams['author']}-${queryParams['tags']}";
    }

}
```

You have to add two parameters to your API method, one named `pathParams` and another named `queryParams`. These two methods must be a Map. However, if you don't have conflicting parameters, you can turn it even easier:

```dart
@API(path: 'beers')
class BeerAPI {

    @GET(path: ':id/comments')
    String get(Map params) {
        return "PathParam: ${params['id']} - QueryParams: ${params['author']}-${params['tags']}";
    }

}
```

Darter merges the parameters coming from the path and query into one single `Map` instance. Nevetheless, take into account that if there're parameters with the same name in both places, the path parameters take precedence and will replace any query parameter using the same name.