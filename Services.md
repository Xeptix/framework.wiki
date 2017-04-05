# Framework Services
The framework adds and extends many services for a vast amount of completely optional features. Until you use `GetService` on a service, it doesn't start up, meaning only the services you trigger will run in your game.

_\* optional argument_

## ThreadService
Soon!

## FrameworkService
`FrameworkService` is the main service, which always starts as soon as the server is created. It currently is internal however future updates will add several useful things to this service.
### method Output
##### `<void> FrameworkService:Output(<string>)`
Not documented.

**This is an internal function and may change without notice. Be careful when using internal items!**

### method DebugOutput
##### `<void> FrameworkService:DebugOutput(<string>)`
Not documented.

**This is an internal function and may change without notice. Be careful when using internal items!**

### method CheckArgument
##### `<mixed> FrameworkService:CheckArgument(<mixed>, <number>, <mixed>, <mixed>)`
Not documented.

**This is an internal function and may change without notice. Be careful when using internal items!**

## FrameworkHttpService
`FrameworkHttpService` is a special internal sub-service of [Framework Service](#frameworkservice).

*Some items in this service are marked as internal and may change without notice. It has undocumented features and not recommended to use those features - security locks may be placed on them in the future. Only use documented items.*

### method QueryString
##### `<string> FrameworkHttpService:QueryString(<table>)`
Converts `<table>` into a proper query string.

Example:

    print(game.FrameworkHttpService:QueryString({a = 1337, b = 420, c = "hello world"})) --> ?a=1337&b=420&c=hello world

### method AppendQueryString
##### `<string> FrameworkHttpService:AppendQueryString(<string>, <string[2]>)`
Returns a new string URL appending a QueryString (`<string[2]>`) to a URL (`<string>`).

Example:

    print(game.FrameworkHttpService:AppendQueryString("https://www.google.com/?yo=fam&d=9", "?a=1337&b=420&c=hello world")) --> https://www.google.com/?yo=fam&d=9&a=1337&b=420&c=hello world

### method Encode
##### `<string> FrameworkHttpService:Encode(<string>)`
Returns a new string [URL-Encoding](https://en.wikipedia.org/wiki/Percent-encoding) `<string>`

Example:

    print(game.FrameworkHttpService:Encode("?a=hello world")) --> ?a=hello%20world

### method Decode
##### `<string> FrameworkHttpService:Decode(<string>)`
Returns a new string [URL-Decoding](https://en.wikipedia.org/wiki/Percent-encoding) `<string>`

Example:

    print(game.FrameworkHttpService:Decode("?a=hello%20world")) --> ?a=hello world

## FrameworkInternalService
FrameworkInternalService` is a special internal sub-service of [Framework Service](#frameworkservice).

**This is an internal service and may change without notice. It is undocumented and not recommended for usage - security locks may be placed in the future.**