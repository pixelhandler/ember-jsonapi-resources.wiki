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

Specific routes may also listen for the `resourceError` event which is triggered when catching an error in the `updateResource()` method of an adapter. In the example below you could use `this.send` to send the error to that route's error action handler or via the bubbling behavior to the application route's error action; or just `throw resp;` to re-throw the error.

```js
/**
  @class PostRoute
  @extends Ember.Route
*/
export default Ember.Route.extend({
  initEvents: Ember.on('init', function() {
    let service = this.get('store.posts');
    if (service) {
      service.on('resourceError', this, function (resp) { this.send('error', resp); });
    }
  })
});
```

If an error is caught it can be re-thrown, if you want to use either the route's `error` action or the route's `error` sub-state (they only seem to work independently) you can define a route-name`-error` route to handle the route's error stub-state and use the `setupController(controller, error)` hook of the error substate which receives the error as the model. (So, you can setup the controller for the template to display those errors.)


Other routes in the application for a resource may have nested structures such as:

```js
Router.map(function() {
  this.route('posts', { path: '/posts' }, function () {
    this.route('list', { path: '/' });
    this.route('detail', { path: '/:post_id' });
    this.route('edit', { path: '/:post_id/edit' });
    this.route('new');
  });
  this.route('not-found', { path: '/*path' });
});
```

The `Ember.Route` prototype for `PostsRoute`, `PostsListRoute`, `PostsDetailRoute`,
`PostsEditRoute`, and `PostsNewRoute` to NOT need to define their own `error` action,
instead the `ApplicationRoute` can handle errors. This does support throwing errors
by your application code as well.

You can handle the `error` action wherever you
choose, at the top route a general purpose handler is ideal for notifications that
can be presented in the application template.

Below is the `ApplicationController` prototype that manages the `errors` and
`errorMessage` properties and also formats server error responses for an
Unprocessable Entity [422] response.

```js
import Ember from 'ember';
const { computed, Controller } = Ember;

/**
  @class ApplicationController
  @extends Ember.Controller
*/
export default Controller.extend({

  /**
    @property {Array} errors
  */
  errors: null,

  /**
    @property {String} errorMessage
  */
  errorMessage: null,

  actions: {
    /**
      @method [actions.dismissErrorMessage]
    */
    dismissErrorMessage() {
      this.setProperties({
        'errorMessage': null,
        'errors': null
      });
    }
  },

  /**
    @property {String} unprocessableEntities - computed from errors, error code: 100
  */
  unprocessableEntities: computed('errors', function() {
    let errors = this.get('errors');
    let fields;
    if (errors && errors.length > 0) {
      // See https://github.com/cerebris/jsonapi-resources#error-codes
      errors = errors.filterBy('code', 100);
      fields = errors.map(function(error) {
        let paths = error.source.pointer.split('/');
        let attr = paths[paths.length - 1].split('_');
        attr = attr.map(function(str) {
          return Ember.String.capitalize(str);
        });
        return attr.join(' ');
      });
    }
    return (!fields) ? '' : 'Invalid fields: ' + fields.join(', ') + '.';
  })
});
```

And in the application template include a condition for displaying the errors:

```hbs
  {{#if errorMessage}}
    <button class="error-message u-full-width" {{action 'dismissErrorMessage'}}>
      <div class='u-pull-right'>X</div>
      {{errorMessage}} - {{unprocessableEntities}}
    </button>
  {{/if}}
```

For the [404] Not Found template…

```has
<h1>Page Not Found</h1>
<p>
  Please try another Url, there is nothing here :|
</p>
```

[422]: http://httpstatus.es/422
[404]: http://httpstatus.es/404

## Discussion

The `ApplicationRoute` `error` action handler can be used to catch and handle various
errors and delegate the displaying of the errors to the ApplicationController and
accompanying HTMLBars application template.

Perhaps another route and template can be added to handle a 500 page as well.

In the Ember JSONAPI Resources addon a [FetchMixin] defines error types for:

* `ServerError` - handles 50x
* `ClientError` - handles 40x
* `FetchError` (default failure) - handles 30x

The error objects thrown by the server for a resource includes the error code. You can
use the codes to determine how to present the error notification or use the error type.

Based on the error code the route can transition to a custom route to handle that specific
error type. In this example a transition is made to a `/not-found` route, that could have
been used `intermediateTransitionTo` to keep the URL unchanged.

There is however a catch to using the route's error action, by doing so the route error
sub-states are not used. An alternative solution would be to not use the route error action
and instead use the route error sub-states and with error templates.

[FetchMixin]: https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/mixins/fetch.js#L156-L184