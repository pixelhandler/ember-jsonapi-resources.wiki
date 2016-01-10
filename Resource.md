A Resource (or 'model') resembles the structure of an object as defined by the JSON API 1.0 Specification. The `Resource` prototype creates hashes for: `attributes`, `relationships`, `links`, `meta`, and has attributes: `id` and `type`. The properties and structure of a model created by extending `Resource` closely follow the objects defined by the JSON API specification.

A resource instance has its `attributes` set through the `deserialize` methods of a serializer after an adapter makes a request. The `attributes` of the resource instance receive the same `attributes` in the payload of the request. The same pattern applies for the `relationships` of a JSON API resource. The `relationships` property of a resoruce instance has all the related URL's to fetch the related resources.

The related objects of a resource are setup using helpers `hasOne` and `hasMany`. The `attr` helper is a computed property that has a getter and setter for the same value on that is set on the "protected" `attributes` hash of the resource object. These helpers are used when you extend `Resource` to create prototypes for the models (resources) in your application.

## Links

- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/models/resource.js)
- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/Resource.html)
- [JSON API Spec for Resource Objects](http://jsonapi.org/format/#document-resource-objects)

## Blueprint

Here is the blueprint for a `resource` (model) prototype:

```javascript
import Ember from 'ember';
import Resource from './resource';
import { attr, hasOne, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: '<%= resource %>',
  service: Ember.inject.service('<%= resource %>'),

  /*
  title: attr('string'),
  published: attr('date'),
  tags: attr('array'),
  footnotes: attr('object'),
  revisions: attr()
  version: attr('number'),
  "is-approved": attr('boolean'),

  author: hasOne('author'),
  comments: hasMany('comments')
  */
});
```

The commented out code is an example of how to setup the attributes and relationships.

For persisted resources, the relationships are async using promise proxy objects. So when a template accesses  the `resource`'s relationship a request is made for the relation. And for new resources, created on the client and not yet persisted there is no promise proxy object/array created for the content of the relationship (see the Working with Relationships section below).

A Resource class to create JSON API resource objects. This is abstract, first define a prototype using Resource.extend({ type: entity }). Model prototypes are registered in the container as factories, they use the options: { instantiate: false, singleton: false }. So, to create a model instance use the owner API or the container to lookup the factory, for example:

```javascript
let owner = Ember.getOwner(this) || this.container;
owner.lookup('model:entity').create({ attributes: { key: value } });
```javascript

## Extending `Resource`

Below are a few resources that are related. A post has one author, and an author has many posts. A post has many comments and a comment has one post. A comment has one commenter and a commenter has many comments.

The `hasOne` and `hasMany` helpers setup a resource prototype to use asynchronous request to fetch the related resource(s) on demand. When the related property is used, for example in a template, then the request is made and after the fetch resolves the related resource(s) are assigned to the relation on the resource.

* A Post Resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasOne, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'post',
  service: Ember.inject.service('posts'),

  title: attr('string'),
  date: attr('date'),
  excerpt: attr('string'),

  author: hasOne('author'),
  comments: hasMany('comments')
});
```

* An Author Resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'author',
  service: Ember.inject.service('authors'),

  name: attr('string'),
  email: attr('string'),

  posts: hasMany('posts')
});
```

* A Comment Resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasOne } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'comment',
  service: Ember.inject.service('comments'),

  body: attr('string'),

  date: Ember.computed('attributes', {
    get() {
      return this.get('attributes.created-at');
    }
  }),

  commenter: hasOne('commenter'),
  post: hasOne('post')
});
```

* A Commenter Resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'commenter',
  service: Ember.inject.service('commenters'),

  name: attr('string'),
  email: attr('string'),
  hash: attr(),

  comments: hasMany('comments')
});
```

### Helpers for defining Attributes

`attr`, `hasOne`, and `hasMany` all help define a Resource prototype (class). The `attr` help may be called without an argument and supports any type; you may also pass a type to enforce that the attribute is set with the desired type, see above examples. You may set an attribute as immutable as well by passing `false` as the second argument.

```js
const immutable = false;
export default Resource.extend({
  type: 'things',
  service: Ember.inject.service('things'),
  "name": attr('string'),
  "created-at": attr('date', immutable),
  "updated-at": attr('date', immutable)
});
```

The relationship helpers `hasOne` and `hasMany` setup the async behavior for fetching related resources using a proxy object/array. And in the case of a new resource with the flag `isNew` set to `true` no proxy for the content of the relationship attributes is created, instead mock objects to temporarily represent the data for the relationship added when creating new records (see the next section, below).

## Working with Relationships

When a `Resource` instance (model) has it's `isNew` property set as `true` (default is `false`). Then the relationships are unknown. The new resource instance does not have any URLs from a server (it's generated by the client). And it's the server's job to inform the client of the relationship URLs, so a **new resource** will only use [resource identifier objects].

The `Resource#updateRelationships` can be used to manage changes to the relationships data object(s). Also there are methods to `addRelationships`, `addRelationship`, `removeRelationships` and `removeRelationship`. The resource identifier objects are not representation of a resource, instead they are identifiers, they include the `id` and `type` only. Since a new resource can't know the URLs for its links until it is persisted by the server the new resource does not construct URLs for its relationships' `links` properties.

Alternatively, existing resources that are fetched from the server (via GET) use a relationship proxy for the computed property that is the reference for the resources relationship(s). Using `hasOne()` and `hasMany()` when defining relationship properties of resource (class) prototype (by extending `Resource`), your model instance uses those properties as promise proxy objects/arrays for the relationships represented. The relationships will be fetched when those relationship properties of a resource are requested (e.g. `model.get('relation')` or by a template, `model.relation`).

The methods, such as `updateRelationships`, which operate on the resources relationships attributes only need to receive arguments for the type and id(s). Instead of treating the model relationships like an ORM and associating instances with instances of models, we only need to track the type and ids for the relationships of a resource. This can be done with resource instances or a list of resource identifier objects (id/type). The `updateRelationships` method calls the resource's service object method `Adapter#patchRelationship` to send PATCH request to the endpoints which operate only on a resources relations.

When creating new resources you may only need to use a resource identifier object to pass the type and id(s) to a resources' relationship via the resource methods that operate on relationships.

[resource identifier objects]: http://jsonapi.org/format/#document-resource-identifier-objects

## Polymorphic Relationships

A resource prototype defines relationships with helpers: `hasOne('relation')` and `hasMany('relations')`. To support a polymorphic association create a resource that represents that association and use it's service to fetch resources. 

The dummy app has an example, it uses resources: `employee`, `product` and `pictures`. The `pictures` have an `imageable` relation which can be either an `employee` or `product` resource. There is no model prototype for the `imageable` resources only a service.

The solution to support polymorphic associations does require an specific service that represents the association, this service only utilizes the `findRelated` method and the URLs provided in the relationship objects of the resource.

Below are some of the modules (resources and service) used to utilize a relation/service for a polymorphic association:

**models/employee.js**

```js
export default Resource.extend({
  type: 'employees',
  service: Ember.inject.service('employees'),

  name: attr(),

  pictures: hasMany('pictures')
});
```

**models/picture.js**

```js
export default Resource.extend({
  type: 'pictures',
  service: Ember.inject.service('pictures'),

  name: attr(),

  imageable: hasOne('imageable') // polymorphic
});
```

**models/product.js**

```js
export default Resource.extend({
  type: 'products',
  service: Ember.inject.service('products'),

  name: attr(),

  pictures: hasMany('pictures')
});
```
**services/imageables.js**

```js
Adapter.reopenClass({ isServiceFactory: true });

export default Adapter.extend(ServiceCache);
```

**templates/pictures/detail.hbs**

```hbs
<p>Name: {{model.name}}</p>
<p>Imageable: {{model.imageable.name}}</p>

{{outlet}}
```

Backend examples:  
- http://guides.rubyonrails.org/association_basics.html#polymorphic-associations
- https://github.com/cerebris/jsonapi-resources#options (used polymorphic option)
- Example API I used for the dummy app: https://github.com/pixelhandler/blog-api/compare/polymorphic-example

*Below is a payload for a resource that uses polymorphic associations.*

There are 3 types: `Employee`, `Product`, `Picture`. The `Picture` belongs to an `Imageable` resource (Employees and Products both use a to-many relation for `pictures`).

In the payload below the request is for `/api/v1/pictures?include=imageable` so the 1st 5 of 6 pictures are returned and included are the imaginable types a few products and an employee.

The links under each picture resource's relationships objects have the url which should return the imageable resource regardless of type. E.g. `/api/v1/pictures/5/imageable` may be an `Employee` and `/api/v1/pictures/4/imageable` may be a `Product`.

```js
{
  "data": [
    {
      "id": "1",
      "type": "pictures",
      "links": {
        "self": "http://localhost:3000/api/v1/pictures/1"
      },
      "attributes": {
        "name": "box of chocolates"
      },
      "relationships": {
        "imageable": {
          "links": {
            "self": "http://localhost:3000/api/v1/pictures/1/relationships/imageable",
            "related": "http://localhost:3000/api/v1/pictures/1/imageable"
          },
          "data": {
            "type": "products",
            "id": "3"
          }
        }
      }
    },
    {
      "id": "2",
      "type": "pictures",
      "links": {
        "self": "http://localhost:3000/api/v1/pictures/2"
      },
      "attributes": {
        "name": "10 foot candy cane"
      },
      "relationships": {
        "imageable": {
          "links": {
            "self": "http://localhost:3000/api/v1/pictures/2/relationships/imageable",
            "related": "http://localhost:3000/api/v1/pictures/2/imageable"
          },
          "data": {
            "type": "products",
            "id": "2"
          }
        }
      }
    },
    {
      "id": "3",
      "type": "pictures",
      "links": {
        "self": "http://localhost:3000/api/v1/pictures/3"
      },
      "attributes": {
        "name": "Hot apple fritter"
      },
      "relationships": {
        "imageable": {
          "links": {
            "self": "http://localhost:3000/api/v1/pictures/3/relationships/imageable",
            "related": "http://localhost:3000/api/v1/pictures/3/imageable"
          },
          "data": {
            "type": "products",
            "id": "1"
          }
        }
      }
    },
    {
      "id": "4",
      "type": "pictures",
      "links": {
        "self": "http://localhost:3000/api/v1/pictures/4"
      },
      "attributes": {
        "name": "Boston Creme"
      },
      "relationships": {
        "imageable": {
          "links": {
            "self": "http://localhost:3000/api/v1/pictures/4/relationships/imageable",
            "related": "http://localhost:3000/api/v1/pictures/4/imageable"
          },
          "data": {
            "type": "products",
            "id": "1"
          }
        }
      }
    },
    {
      "id": "5",
      "type": "pictures",
      "links": {
        "self": "http://localhost:3000/api/v1/pictures/5"
      },
      "attributes": {
        "name": "Bill at EmberConf"
      },
      "relationships": {
        "imageable": {
          "links": {
            "self": "http://localhost:3000/api/v1/pictures/5/relationships/imageable",
            "related": "http://localhost:3000/api/v1/pictures/5/imageable"
          },
          "data": {
            "type": "employees",
            "id": "1"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "3",
      "type": "products",
      "links": {
        "self": "http://localhost:3000/api/v1/products/3"
      },
      "attributes": {
        "name": "Chocolates"
      },
      "relationships": {
        "pictures": {
          "links": {
            "self": "http://localhost:3000/api/v1/products/3/relationships/pictures",
            "related": "http://localhost:3000/api/v1/products/3/pictures"
          }
        }
      }
    },
    {
      "id": "2",
      "type": "products",
      "links": {
        "self": "http://localhost:3000/api/v1/products/2"
      },
      "attributes": {
        "name": "Candy Canes"
      },
      "relationships": {
        "pictures": {
          "links": {
            "self": "http://localhost:3000/api/v1/products/2/relationships/pictures",
            "related": "http://localhost:3000/api/v1/products/2/pictures"
          }
        }
      }
    },
    {
      "id": "1",
      "type": "products",
      "links": {
        "self": "http://localhost:3000/api/v1/products/1"
      },
      "attributes": {
        "name": "Donuts"
      },
      "relationships": {
        "pictures": {
          "links": {
            "self": "http://localhost:3000/api/v1/products/1/relationships/pictures",
            "related": "http://localhost:3000/api/v1/products/1/pictures"
          }
        }
      }
    },
    {
      "id": "1",
      "type": "employees",
      "links": {
        "self": "http://localhost:3000/api/v1/employees/1"
      },
      "attributes": {
        "name": "Bill Heaton"
      },
      "relationships": {
        "pictures": {
          "links": {
            "self": "http://localhost:3000/api/v1/employees/1/relationships/pictures",
            "related": "http://localhost:3000/api/v1/employees/1/pictures"
          }
        }
      }
    }
  ],
  "meta": {
    "page": {
      "total": 7,
      "sort": [
        {
          "field": "id",
          "direction": "asc"
        }
      ],
      "offset": 0,
      "limit": 5
    }
  },
  "links": {
    "first": "http://localhost:3000/api/v1/pictures?include=imageable&page%5Blimit%5D=5&page%5Boffset%5D=0",
    "next": "http://localhost:3000/api/v1/pictures?include=imageable&page%5Blimit%5D=5&page%5Boffset%5D=5",
    "last": "http://localhost:3000/api/v1/pictures?include=imageable&page%5Blimit%5D=5&page%5Boffset%5D=2"
  }
}
```