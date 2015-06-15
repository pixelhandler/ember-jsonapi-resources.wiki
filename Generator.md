When you generate a `Resource` the associated object prototypes are also created. Use `ember generate resource name`

### Resource Generator

Generate a resource (model with associated adapter, serializer and service):

    ember generate resource entityName

Use the singular form of the name for your resource (entityName).

The blueprint for a `resource` re-defines the Ember CLI `resource` generator.
So you'll need to generate an associated route like so:

    ember generate route entityName

### Examples

* [Post Resource](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/models/post.js)
* [Post Adapter](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/adapters/post.js)
* [Post Serializer](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/serializers/post.js)
* [Posts Service](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/services/posts.js)
* [Post Initializer](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/initializers/post.js)
