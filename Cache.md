Managing a distributed cache requires flexibility. When a client application receives a representation of a resource from a server, the client should be able to expire that cached object (in the browser application) based on the response headers; or by whatever means the developer chooses.

The `store` object caches deserialized resources using the service instance for each resource. The caching plan for a service is simply a mixin that can be easily customized. To begin with, the `resource` (model) prototype and the `service-cache` mixin work together to provide a basic plan. A `resource` service is a combination of an `adapter`, `serializer` and `cache` object. The `service` is also injected into the `resource` (model) objects.

When using `?include=relation` in a request for a resource, the (related) included resources will be deserialized and cached using the `cacheDuration` value set on the resource prototype (model).

The `ServiceCacheMixin` is used to provide the strategy for caching. The default `service-cache` mixin provides a basic caching plan using a time value for exiration, which is a property of the resource (defaults to 7 minutes).

The `store` service is a facade for the services associated with each resource. The service is an extension of that adapter with a mixin for the caching strategy for that entity. Calling `this.store.find('entity')` in a route's model hook will lookup the service for that entity and call that service's `find` method. The service is a combination of an adapter, cache mixin, and associated serializer for the same entity. 

## Links

- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/mixins/service-cache.js)
- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ServiceCacheMixin.html)