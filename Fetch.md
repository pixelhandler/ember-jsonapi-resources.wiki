The `FetchMixin` provides the branching behavior for using `window.fetch` and `Ember.$.ajax`, 
The methods are `_fetch` and `_ajax`. Depending on the boolean flags for `useAjax` (manually set,
detfault is `false`) and `useFetch` (computed) the [Fetch API] or XHR (via polyfill or jQuery) will be used.

The `AuthorizationMixin` provides a strategy for auth using a token in the request headers. In the case of
using XHR (in apps that opt into `useAjax` or if the computed `useFetch` property determines a false outcome
(browser doesn't support well, e.g. Firefox) an AJAX prefilter setups up the authorization headers.

[Fetch API]: https://fetch.spec.whatwg.org