See the source code at : https://github.com/pixelhandler/ember-jsonapi-resources/blob/master/addon/models/resource.js

### A Resource (Or a 'Model')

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