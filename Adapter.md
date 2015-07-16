The service is a combination of an adapter, cache mixin, and associated serializer for the same entity. The service is an extension of that adapter with a mixin for the caching strategy for that entity.

An example `PostAdapter` that extends the `ApplicationAdapter`:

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

In this example a custom URL is configured using the `url` property and a config setting in the consuming application's `config/environment.js` file.

Also, the `fetchUrl` method is used to manipulate the URL. In this case the API server is running on a domain that is proxied into the same domain as the client application. So, to make a request on the same domain the proxied domain needs to be replaced. The configuration and any custom use of URLs is up to the developer using the `url` property in combination with the `fetchUrl` method.

The adapter method `fetchAuthorizationHeader` uses two properties for including the Authoriztion Header in your fetch request: `authorizationCredential` and `authorizationHeaderField`. You have two options to customize the for sending credentials with your requests.

### Links:

- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/ApplicationAdapter.html)
- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/adapters/application.js)
- [Custom HTTP Authorization](Customizing-your-Authorization-Header)
