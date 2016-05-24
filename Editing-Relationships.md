## To-One

Use the store or service `patchRelationship` method.

The JSON API 1.0 Specification indicates that a PATCH request can be used to create/update/remove a `to-one` relation.

When creating or adding the payload will include a "resource identifier object" (type and id) assigned to the `data` node.

When removing the payload will assign `null` to the `data` node.

- See: <http://jsonapi.org/format/#crud-updating-to-one-relationships>

## To-Many

Use the store or service `createRelationship` method to add a `to-many` relation.

When creating (adding) a new relation the adapter will make a POST request that includes a array assigned to the `data` node which includes one "resource identifier object" (type and id) - the relation to be added.

Use the store or service `deleteRelationship` method to remove a `to-many` relation.

When removing a relation the adapter will make a DELETE request which includes a array assigned to the `data` node which includes one "resource identifier object" (type and id) - the relation to be deleted.

Use the store or service `patchRelationship` method to replace app of the `to-many` relations.

The JSON API 1.0 Specification indicates that if the server does not support replacing all of a resource's relations that a 403 response must be returned. Otherwise, the PATCH request will result in a total replacement of all the relations.

When replacing all of a resource's relations the adapter will make a PATCH request which includes a array assigned to the `data` node which includes one or more "resource identifier object" (type and id) - the relations to replace the existing ones.

- See: <http://jsonapi.org/format/#crud-updating-to-many-relationships>