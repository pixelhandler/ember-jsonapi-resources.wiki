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

To customize your HTTP Authorization credentials used by the Adatper#fetch
method see [Custom HTTP Authorization](Customizing-your-Authorization-Header).
