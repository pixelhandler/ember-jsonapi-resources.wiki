See the source code at : https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/models/resource.js

## A Resource

(Or a 'Model') Follows the structure of an object as defined by the JSON API 1.0 Specification. The `Resource` prototype creates hashes for: `attributes`, `relationships`, `links`, `meta`, and has attributes: `id` and `type`.

See the code documentation for a [Resource](http://pixelhandler.github.io/ember-jsonapi-resources/docs/classes/Resource.html)

## Blueprint

Here is the blueprint for a `resource` (model) prototype:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasOne, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: '<%= entity %>',
  service: Ember.inject.service('<%= resource %>'),

  /*
  title: attr(),
  date: attr(),

  author: hasOne('author'),
  comments: hasMany('comments')
  */
});
```

The commented out code is an example of how to setup the relationships.

The relationships are async using promise proxy objects. So when a template accesses  the `resource`'s relationship a request is made for the relation.

## Extending `Resource` to create your prototypes:

A Post resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasOne, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'post',
  service: Ember.inject.service('posts'),

  title: attr(),
  date: attr(),
  excerpt: attr(),

  author: hasOne('author'),
  comments: hasMany('comments')
});
```

An Author resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'author',
  service: Ember.inject.service('authors'),

  name: attr(),
  email: attr(),

  posts: hasMany('posts')
});
```

A Comment resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasOne } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'comment',
  service: Ember.inject.service('comments'),

  body: attr(),

  date: Ember.computed('attributes', {
    get() {
      return this.get('attributes.created-at');
    }
  }),

  commenter: hasOne('commenter'),
  post: hasOne('post')
});
```

A Commenter resource:

```javascript
import Ember from 'ember';
import Resource from 'ember-jsonapi-resources/models/resource';
import { attr, hasMany } from 'ember-jsonapi-resources/models/resource';

export default Resource.extend({
  type: 'commenter',
  service: Ember.inject.service('commenters'),

  name: attr(),
  email: attr(),
  hash: attr(),

  comments: hasMany('comments')
});
```