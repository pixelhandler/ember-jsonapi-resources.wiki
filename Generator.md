When you generate a `Resource` the associated object prototypes are also created. Use `ember generate resource name`

### Resource Generator

Generate a resource (model with associated adapter, serializer, service and initializer):

    ember generate jsonapi-resource entityName

Use the singular form of the name for your resource (entityName).

The blueprint for a `jsonapi-resource` does not generate a route.
You can generate a route using the same name or use a different name that
represents the user interface:

    ember generate route entityName

The arguments are passed to the `jsonapi-model` blueprint so that `attr`,
`has-one`, and `has-many` computed properties can be generated.

    ember generate jsonapi-resource article title:string version:number author:has-one:user

If you are using the pod file structure in your ember-cli project use the `--pod`
arguement with your generator

    ember generate jsonapi-resource user name:string articles:has-many:articles --pod

### Examples

* [Post Resource](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/models/post.js)
* [Post Adapter](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/adapters/post.js)
* [Post Serializer](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/serializers/post.js)
* [Posts Service](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/services/posts.js)
* [Post Initializer](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/tests/dummy/app/initializers/post.js)