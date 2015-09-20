A `resource` service is a combination of an `adapter`, `serializer` and `cache` object. The `service` is also injected into the `resource` (model) objects.

## Extending `ApplicationSerializer`

A example `PostSerializer` to be use with a `PostAdatper` in a `PostService`:

```javascript
import ApplicationSerializer from 'ember-jsonapi-resources/serializers/application';

export default ApplicationSerializer.extend();
```

Extending the application serializer for an entity provides a prototype to customize if you need to.

The serializer instance has methods to `serialize` and `deserialize` as well as `serializeChanged`. A service object combined with its related Resource instances communicate eventes using [Ember.Evented](http://emberjs.com/api/classes/Ember.Evented.html). So, when a resource has changed properties the `attributeChanged` event is trigger on the service which in turn calls it's serializer's `serializeChanged` method to perpare only the attributes to be patched using the adapter's `updateResource` method.


### Attribute Transforms

In order to apply any available attribute transformations, the convention used by
the serializer uses the attribute name first and secondarily the type of the
attribute that you define by extending the TransformMixin.

A Date type transform is provided. The serializer will look for a method to transform
like `serializeDateAttribute` and `deserializeDateAttribute` for any attribute with
setup with attr('date').

You can create per attribute (name) transforms as well. The serializer will look use
a convention to lookup the transform, e.g. `serializeUpdatedAtAttribute` and
`deserializeUpdatedAtAttribute` setup with `attr('updated-at', false)` (immutable).

During transformation a method based on the name of the attribute takes
priority over a transform method based on the type of attribute, e.g. date.

### Links

- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ApplicationSerializer.html)
- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/serializers/application.js)