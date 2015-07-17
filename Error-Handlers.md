Error handlers are useful to handle exceptions thrown from your API but not caught in your API method.To make it clear, suppose you ask your persistence mechanism to find an object with a specific id. However, the mechanism doesn't find this object and throws an exception named `ObjectNotFoundException`. There're two possibilites available to you: you can wrap the call to the persistence mechanism inside a `try catch` or create a generic error handler.

The first approach isn't good, because you'll need to wrap your code inside a `try catch` every time you need to call your persistence mechanism. The second approach is your best option! You define an error handler creating a method and annotating it with `@ErrorHandler()`.

```dart
@API(path: 'beers')
class BeerAPI {

   @ErrorHandler
   Response handleObjectNotFoundException(ObjectNotFoundException ex) {
       return new Response()
           ..statusCode = 404
           ..body = '{"error": "Object Not Found"}';
   }

}
```

Take into account that exceptions thrown in an included API can be caught by error handlers from the parent API.