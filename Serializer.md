A `resource` service is a combination of an `adapter`, `serializer` and `cache` object. The `service` is also injected into the `resource` (model) objects.

## Extending ApplicationSerializer

A example PostSerializer to be use with a PostAdatper in a PostService:

```javascript
import ApplicationSerializer from 'ember-jsonapi-resources/serializers/application';

export default ApplicationSerializer.extend();
```

### Links

- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ApplicationSerializer.html)
- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/serializers/application.js)