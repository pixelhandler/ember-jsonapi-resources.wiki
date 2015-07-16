## HTTP Authorization Mixin

Provides configuration for HTTP Authorization; a mixin class for storage of a
credential/token value to use with an HTTP Authorization request-header credential.

The default solution is to use `localStorage['AuthorizationHeader']` (for the
credential) to set the HTTP 'Authorization' request-header (which is assigned
by the ApplicationAdapter#fetchOptions method after a call to ApplicationAdapter#fetch).

Adds a new method to the adapter `fetchAuthorizationHeader` which assigns the
request-header using properties provided by the AuthorizationMixin
`authorizationCredential` and `authorizationHeaderField`. 

The default value of the `authorizationHeaderField` property is `'AuthorizationHeader'`.
The default behavior of the computed property `authorizationCredential` is to
get/set `localStorage['AuthorizationHeader']`.

The mixin is combined with the adapter in the application adapter to provide the
option to add an "Authorization" header with a "credential/token" value (which
is used by `window.fetch`, in the adapter).

The example below should work for using ember-simple-auth…

In your Ember CLI app use `ember g mixin authorization`; then configure the
`authorizationHeaderStorageKey` used in your localStorage and also redefine the
computed property `authorizationCredential` which reads your stored
credentials/token value.

```js
import AuthorizationMixin from 'ember-jsonapi-resources/mixins/authorization';

AuthorizationMixin.reopen({
  authorizationHeaderStorageKey: 'ember_simple_auth:session',
  authorizationCredential: Ember.computed({
    get(key) {
      key = this.get('authorizationHeaderStorageKey');
      const simpleAuthSession = JSON.parse(window.localStorage.getItem(key));
      return 'Bearer ' + simpleAuthSession.secure.access_token;
    }
});
```
