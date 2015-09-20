The `FetchMixin` provides the branching behavior for using `window.fetch` and `Ember.$.ajax`, 
The methods are `_fetch` and `_ajax`. Depending on the boolean flags for `useAjax` (manually set,
detfault is `false`) and `useFetch` (computed) the [Fetch API] or XHR (via polyfill or jQuery) will be used.

[Fetch API]: https://fetch.spec.whatwg.org