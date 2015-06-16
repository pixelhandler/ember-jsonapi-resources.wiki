Each `resource` has an associated service that is used by the `store`. A service for a resource works to persist an instance of that entity using crud operations with HTTP verbs: CREATE, PATCH, GET, DELETE. The service is named after the nouns of your JSON API server. For example a post entity may be requested using GET `/api/v1/posts` or GET `/api/v1/posts/1`. The `service` instance is a singleton that is registered on the application's container with that pluralized name for the entity. The initializer for the resource does the wiring to connect the references for the associated objects that interact to provide a `service` for your resource.

The initializer is created together with the resource, using the `ember generate resource <entity>` command.

## Resource Services

A `resource` service is a combination of an `adapter`, `serializer` and `cache` object. The `service` is also injected into the `resource` (model) objects.

The caching plan for a service is simply a mixin that can be easily customized. To begin with, the `resource` (model) prototype and the `service-cache` mixin work together to provide a basic plan.

### Collaborators

Service objects are "evented" to facilitate close to real-time updates:

- When an `attr` is `set` and the value has changed an `attributeChanged` event is triggered on the `resource`'s `service` object. By default, the adapter listens to this event and handles it with a call to `updateResource`.
- The `resource` `adapter`'s `updateResource` method sends a PATCH request with only the data for the changed attributes with a payload created by the `serializer`'s `serializeChanged` method.

You may want to buffer changes on the resource when passing it into a component by using [ember-buffered-proxy]. Or, you could just re-define the `resource`'s `adapter` prototype so that `initEvents` returns a noop instead of listening for the `attributeChanged` event.

[ember-buffered-proxy]: https://github.com/yapplabs/ember-buffered-proxy

## Example `PostsService`

```javascript
import Adapter from '../adapters/post';
import ServiceCache from 'ember-jsonapi-resources/mixins/service-cache';

Adapter.reopenClass({ isServiceFactory: true });

export default Adapter.extend(ServiceCache);
```

## Links

- [generated services in test app](https://github.com/pixelhandler/ember-jsonapi-resources/tree/master/tests/dummy/app/services)