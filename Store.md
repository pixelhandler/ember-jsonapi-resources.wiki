### Store Service

A `store` service is injected into the routes. This is similar to how [Ember Data](https://github.com/emberjs/data) uses a `store`, but the `resource` is referenced in the plural form (like your API endpoint).

[This is the interface for the `store`](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/services/store.js) which is a facade  for the service for a specific `resource`. Basically you call the `store` methods and pass in the `resource` name, e.g. 'posts' which interacts with the service for  your `resource`.

An example `route`:

```javascript
import Ember from 'ember';

export default Ember.Route.extend({
  model() {
    return this.store.find('post');
  }
});
```

The store object will pluralize the type to lookup the resources' service objects.

## Links

- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/services/store.js)
- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/StoreService.html)