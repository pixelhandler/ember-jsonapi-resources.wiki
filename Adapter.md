The service is a combination of an adapter, cache mixin, and associated serializer for the same entity. The service is an extension of that adapter with a mixin for the caching strategy for that entity.

An Post adapter that extends the `ApplicationAdapter`:

```javascript
import ApplicationAdapter from 'ember-jsonapi-resources/adapters/application';
import config from '../config/environment';

export default ApplicationAdapter.extend({
  type: 'post',

  url: config.APP.API_PATH + '/posts',

  fetchUrl: function(url) {
    const proxy = config.APP.API_HOST_PROXY;
    const host = config.APP.API_HOST;
    if (proxy && host) {
      url = url.replace(proxy, host);
    }
    return url;
  }
});
```

### Links:

- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ApplicationAdapter.html)
- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/adapters/application.js)