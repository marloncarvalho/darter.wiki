Darter is available as a Pub package at [Pub](http://pub.dartlang.org/). All you have to do is add Darter as a dependency in your project. But first, lets start creating our project:

* Create a new directory named **mydarter**.
* In this directory, create a file named pubspec.yaml and put the code above inside it.

```
name: beer
version: 0.0.1
author: Your Name
description: API for exposing beer data.
homepage: Your Homepage
environment:
  sdk: '>=1.8.3 <2.0.0'
dependencies:
  collection: '>=1.1.1 <2.0.0'
  darter: '0.0.1.beta'
```

* Run `pub get` to update your project dependencies
* Create a file named `main.dart` in the project's main directory. 
* Add the following code to this file.

```dart
library beer;

import 'package:darter/darter.dart';

@API(path: 'beers')
class BeerAPI { 

 @GET()
 List get() {
    return ["Beer 1", "Beer 2"];
  }

}

main() {
  new DarterServer()
    ..addApi(new BeerAPI())
    ..start();
}
```

We've just created our first API using Darter. Easy, right? Now we need to run our server and test if everything is going ok. In the command line, just type `dart main.dart`, open your favorite browser, and point it to the address `http://localhost:8080/beers`. You'll see a JSON Array containing two Strings.

Now that you have our first API up and running, lets make it more interesting. Lets turn it possible to create, update, list, get and delete beers!