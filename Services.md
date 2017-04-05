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

** This is an internal service and may change without notice. It is undocumented and not recommended for usage - security locks may be placed in the future. **

## FrameworkInternalService
FrameworkInternalService` is a special internal sub-service of [Framework Service](#frameworkservice).

** This is an internal service and may change without notice. It is undocumented and not recommended for usage - security locks may be placed in the future. **