## Problem

Handing data persistence operations (CRUD: create, read, update, delete) between
your Ember (client) application and API server requires fault tolerance and needs
to inform users how to recover from common error conditions, e.g. 40x, 50x errors.

## Solution

Ember routes have an `error` action to that is called in response to errors in the
routing, including the hooks for fetching data (beforeModel, model, afterModel).

Since actions in Ember routes bubble up, the "Application" route is the top most
route which can catch errors and can be utilized to handle server errors and
notify users.

Here is an ApplicationRoute prototype (class):

```js
/**
  @class ApplicationRoute
  @extends Ember.Route
*/
export default Ember.Route.extend({

  actions: {
    error(resp, transition) {
      if (!resp || resp && !resp.errors) {
        Ember.Logger.error(resp);
        return;
      }
      this.onResourceError(resp);
      let codes = resp.errors.reduce(function (errorCodes, error) {
        if (errorCodes.indexOf(error.code) === -1) {
          errorCodes.push(error.code);
        }
        return errorCodes;
      }, []);
      if (codes.indexOf(404) !== -1) {
        Ember.Logger.error('404: ' + transition.intent.url);
        this.transitionTo('/not-found');
      }
    }
  },

  onResourceError(resp) {
    this.controllerFor('application').setProperties({
      'errors': resp.errors,
      'errorMessage': resp.message
    });
  }
});

```

## Discussion