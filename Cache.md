Managing a distributed cache requires flexibility. When a client application receives a representation of a resource from a server, the client should be able to expire that cached object (in the browser application) based on the response headers; or by whatever means the developer chooses. The caching plan for a service is simply a mixin (`ServiceCacheMixin`) that can be easily customized. 

The default `service-cache` mixin provides a basic caching plan using a time value for exiration, which is a property of the resource (defaults to 7 minutes).

Using this mixin, the `store` caches deserialized resources. The `resource` (model) prototype and the `service-cache` mixin work together to provide a basic plan. (A `resource` service is a combination of an `adapter`, `serializer` and `cache` object. The `service` is also injected into the `resource` (model) objects.)

When using `?include=relation` in a request for a resource, the included resources will be deserialized and cached using the `cacheDuration` value set on the Resource prototype (model) for that entity (type).

The `store` service is a facade for the services associated with each resource type. The `service` is an extension of an adapter, for a specific type of resource (entity), using a mixin for the caching strategy. Calling `this.store.find('entity')` in a route's model hook will lookup the service for that entity and call that that service's `find` method. The service is a combination of an adapter, cache mixin, and associated serializer, all for that specific entity. 

## Cache methods

The application adapter and serializer utilize a couple hooks to interact with the service's cache.

The adapter will call a `cacheResource` methods which my default is a noop, the mixin provices the method.

The service cache mixin defines a `cacheLookup` method to retrieve a resource from the service's cache.


## Links

- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/mixins/service-cache.js)
- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ServiceCacheMixin.html)