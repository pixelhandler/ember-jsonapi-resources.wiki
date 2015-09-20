A Resource (or 'model') resembles the structure of an object as defined by the JSON API 1.0 Specification. The `Resource` prototype creates hashes for: `attributes`, `relationships`, `links`, `meta`, and has attributes: `id` and `type`. The properties and structure of a model created by extending `Resource` closely follow the objects defined by the JSON API specification.

A resource instance has its `attributes` set through the `deserialize` methods of a serializer after an adapter makes a request. The `attributes` of the resource instance receive the same `attributes` in the payload of the request. The same pattern applies for the `relationships` of a JSON API resource. The `relationships` property of a resoruce instance has all the related URL's to fetch the related resources.

The related objects of a resource are setup using helpers `hasOne` and `hasMany`. The `attr` helper is a computed property that has a getter and setter for the same value on that is set on the "protected" `attributes` hash of the resource object. These helpers are used when you extend `Resource` to create prototypes for the models (resources) in your application.

## Links

- [source code](https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/models/resource.js)
- [generated docs](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/Resource.html)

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

The commented out code is an example of how to setup the relationships.

The relationships are async using promise proxy objects. So when a template accesses  the `resource`'s relationship a request is made for the relation.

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