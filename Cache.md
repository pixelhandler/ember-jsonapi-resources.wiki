Managing a distributed cache requires flexibility. When a client application receives a representation of a resource from a server, the client should be able to expire that cached object (in the browser application) based on the response headers; or by whatever means the developer chooses. The caching plan for a service is simply a mixin (`ServiceCacheMixin`) that can be easily customized. 

The default `service-cache` mixin provides a basic caching plan using a time value for expiration, which is a property of the resource (defaults to 7 minutes).

Using this mixin, the `store` caches deserialized resources. The `resource` (model) prototype and the `service-cache` mixin work together to provide a basic plan. (A `resource` service is a combination of an `adapter`, `serializer` and `cache` object. The `service` is also injected into the `resource` (model) objects.)

When using `?include=relation` in a request for a resource, the included resources will be deserialized and cached using the `cacheDuration` value set on the Resource prototype (model) for that entity (type).

The `store` service is a facade for the services associated with each resource type. The `service` is an extension of an adapter, for a specific type of resource (entity), using a mixin for the caching strategy. Calling `this.store.find('entity')` in a route's model hook will lookup the service for that entity and call that that service's `find` method. The service is a combination of an adapter, cache mixin, and associated serializer, all for that specific entity. 

## Cache methods

The application adapter and serializer utilize a couple hooks to interact with the service's cache.

The adapter will call a `cacheResource` methods which my default is a noop, the mixin provices the method.

The service cache mixin defines a `cacheLookup` method to retrieve a resource from the service's cache.

## Using the cache

The [default cache handing properties][resource-cache] of a Resource are `cacheDuration` and `isCacheExpired` - the `cacheDuration` property can be set when extending the `Resource` prototype and/or a computed property for `isCacheExpired` may be re-defined. These two properties can be used to determine if the resource instance can be returned from memory (cache) or should be fetched again.

The `cacheLookup` method defined in the the `CacheMixin`, utilized in a Resource's service, returns only **non-expired** resource instances. This method is called when finding related resources.

Think of the use case where a `post` has many `comments`. Those `comments` each have one `commenter`. However the `commenters` may not be unique, some `commenters` may have commented more than once on that same `post`. When the proxied relation of a resource is resolved the proxy will first try find the relation using a `promiseFromCache`, otherwise call `service.findRelated`. This prevents duplicate, redundante and uncessesary requests for data during the process of finding each related item in a has many association.

The Adapter#fetch method always makes a request and will replace the cached resource. If you want to load data from cache use the `store.all` method.

Below is an example model hook in a route that first checks the cache and otherwise fetches the resource from the server.

```javascript
model(params) {
  return new Ember.RSVP.Promise(function (resolve, reject) {
    let found = this.store.all('posts').filter(function (post) {
      return post.get('id') === params.post_id;
    });
    if (found.get('length') > 0) {
      resolve(found[0]);
    } else {
      let options = {
        id: params.post_id,
        query: { include: 'author,comments' }
      };
      this.store.find('post', options).then(
        function (post) {
          resolve(post);
        },
        function (error) {
          reject(error);
        }
      );
    }
  }.bind(this));
}
```

[resource-cache]: https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/models/resource.js#L217-L233

## Links

- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/mixins/service-cache.js)
- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ServiceCacheMixin.html)
