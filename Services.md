Each `resource` has an associated service that is used by the `store`.

## Resource Services

A `resource` service is a combination of an `adapter`, `serializer` and `cache`  object. The `service` is also injected into the `resource` (model) objects.

The caching plan for a service is simply a mixin that can be easily customized. To begin with, the `resource` (model) prototype and the `service-cache` mixin work together to provide a basic plan.

The services are "evented" to facilitate close to real time updates.

An `attr` of the resource is a computed property to the actual attribute in an  `attributes` hash on the `resource` (model) instance.

When an `attr` is `set` and the value has changed an `attributeChanged` event is triggered on the `resource`'s service object. By default, the adapter listens to this event and handles it with a call to `updateResource`.

The `resource` `adapter`'s `updateResource` method sends a PATCH request with only the data for the changed attributes.

You might want to buffer changes on the resource that is passed into a component using [ember-buffered-proxy], or you could just re-define the `resource`'s `adapter` prototype so that `initEvents` returns a noop instead of listening for the `attributeChanged` event.

[ember-buffered-proxy]: https://github.com/yapplabs/ember-buffered-proxy

## Example PostService

```javascript
import Adapter from '../adapters/post';
import ServiceCache from 'ember-jsonapi-resources/mixins/service-cache';

Adapter.reopenClass({ isServiceFactory: true });

export default Adapter.extend(ServiceCache);
```