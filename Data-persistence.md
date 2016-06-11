- An Adapter is used with each Resource type.
- The adapter is extended to create the Service object for the Resource.
- The Store service is a facade to each Service object per Resource type.

The Service for a Resource instance includes CRUD methods to persist resources.
These methods are defined in the `ApplicationAdapter`.

As a convenience there is a `ResourceOperationsMixin` which provides a shortcut on
the Resource instance to persist data via the Resource's injected service object.

Method | Description
------ | ----------
`createResource` | Creates a new resource using POST
`updateResource` | Updates an existing resource using PATCH
`deleteResource` | Delete an existing resource using DELETE
`createRelationship` | Uses url from resource to POST a to-many relation 
`updateRelationship` | Uses url from resource to PATCH relation, to-one or to-many (replaces all)
`deleteRelationship` | Uses url from resource to DELETE a to-many relation