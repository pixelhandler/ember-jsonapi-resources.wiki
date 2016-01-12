A Mixin class for methods to transform `Resource` attribute values, it defines
`date` attribute methods to `serialize` and `deserialize` the date(time) to and
from ISO Format for use with `attr('date')`.

Any valid attribute type (string, boolean, number, object, array, date) can be
added to your app, just generate a transforms mixin and define other types if
needed, and use the type when defining a resource attribute, e.g. attr('array').

A Date type transform is provided. The serializer will look for a method to transform
like `serializeDateAttribute` and `deserializeDateAttribute` for any attribute with
setup with attr('date').

In the `addon/utils` folder the `TransformDateAttribute` class is defined. The
design is that a transform can be used anywhere in your application, aside for
(de)serializing JSON between client and server request and responses.

In order to apply any available attribute transformations, the convention used by
the serializer uses the attribute name first and secondarily the type of the
attribute that you define by extending the TransformMixin.

You can create per attribute (name) transforms as well. The serializer will look use
a convention to lookup the transform, e.g. `serializeUpdatedAtAttribute` and
`deserializeUpdatedAtAttribute` setup with `attr('updated-at', false)` (immutable).

During transformation a method based on the name of the attribute takes
priority over a transform method based on the type of attribute, e.g. date.

Below is the default `Date` type transform used in combination with the `attr`
helper, e.g. `attr('date')`.

```js
/**
  @module ember-jsonapi-resources
  @submodule transforms
**/

import Ember from 'ember';
import { dateTransform } from 'ember-jsonapi-resources/utils/transforms';

/**
  @class TransformsMixin
*/
export default Ember.Mixin.create({
  /**
    @method serializeDateAttribute
    @param {Date|String} date
    @return {String|Null} date value as ISO String for JSON payload, or null
  */
  serializeDateAttribute(date) {
    return dateTransform.serialize(date);
  },

  /**
    @method deserializeDateAttribute
    @param {String} date usually in ISO format, must be a valid argument for Date
    @return {Date|Null} date value from JSON payload, or null
  */
  deserializeDateAttribute(date) {
    return dateTransform.deserialize(date);
  }
});
```

I like using utilities for transforms so I can use the transform utility anywhere
in my app, by the serializer or anywhere I need to.

The transforms utility prototype used by the `Date` type transform:

**ember-jsonapi-resources/addon/utils/transforms**

```js
/**
  @module ember-jsonapi-resources
  @submodule utils
**/

import { isBlank, isType } from 'ember-jsonapi-resources/utils/is';

/**
  @class TransformDateAttribute
*/
class TransformDateAttribute {

  /**
    @method serialize
    @param {Date|String} date
    @return {String|Null} date value as ISO String for JSON payload, or null
  */
  serialize(date) {
    if (isBlank(date) || date === '') {
      date = null;
    } else if (isType('date', date)) {
      date = date.toISOString();
    } else if (isType('string', date)) {
      date = new Date(date);
    }
    return (date) ? date : null;
  }

  /**
    @method deserialize
    @param {String} date usually in ISO format, must be a valid argument for Date
    @return {Date|Null} date value from JSON payload, or null
  */
  deserialize(date) {
    if (isBlank(date)) {
      date = null;
    } else if (isType('string', date) || isType('number', date)) {
      date = new Date(date);
    }
    return (date) ? date : null;
  }
}

export let dateTransform = new TransformDateAttribute();
```

If you are using JSONAPI::Resources, you may have [Value Formatters], in use.
In this library The nomenclature is slightly different, "transforms" are the same as
value formatters but indented for general use. Ember Data has a `Transform` feature
as well. In this library a transform is the object that defines the client-side value
formatting for your Resource attributes via `serialize` and `deserialize` functions.

[Value Formatters]: https://github.com/cerebris/jsonapi-resources#value-formatters

## Generator

The `jsonapi-transform-mixin` generates a mixin to use with your serializer for specific attributes that you have transform objects for.

Example workflow for adding a custom transform for the status attribute of a post resource (model):

    ember g jsonapi-dictionary status active:Active pending:Pending archived:Archive
    ember g jsonapi-transform status
    ember g jsonapi-transform-mixin post status

The generated `app/utils/dictionaries/status.js` file:

```javascript
const dictionary = Object.create(null);

dictionary["active"] = "Active";
dictionary["pending"] = "Pending";
dictionary["archived"] = "Archive";

export default Object.freeze(dictionary);
```

The generated `app/transforms/status.js` file:

```javascript
import TransformMap from 'ember-jsonapi-resources/utils/transform-map';
import dictionary from '../utils/dictionaries/status';

class TransformStatusAttribute extends TransformMap {

  deserialize(serialized) {
    return this.lookup(serialized);
  }

  serialize(deserialized) {
    return this.lookup(deserialized, 'values');
  }

}

export default new TransformStatusAttribute(dictionary);
```

The generated `app/mixins/post-transforms.js` file:

```javascript
import Ember from 'ember';
import statusTransform from '../transforms/status';

export default Ember.Mixin.create({

  deserializeStatusAttribute(serialized) {
    return statusTransform.deserialize(serialized);
  },

  serializeStatusAttribute(deserialized) {
    return statusTransform.serialize(deserialized);
  }

});
```

To add the transform to a `PostSerializer` just add the mixin to the serializer generated
when you created your resource (`ember g jsonapi-resource post title:string body:string status:string`)

The generated `appx/serializers/post.js` file:

```javascript
import ApplicationSerializer from './application';

export default ApplicationSerializer.extend({
});
```

…will need to be manually updated like so:

```javascript
import ApplicationSerializer from './application';
import PostTransformsMixin from '../mixins/post-transforms.js'

export default ApplicationSerializer.extend(PostTransformsMixin);
```

## Use Anywhere

You can use a transform object anywhere in your code, aside from a mixin in your serializer. 

Perhaps you want to have a dropdown for a form field that has only the values you defined in
a dictionary util and also a transform (for that dictionary object). Just import the transform.

    import statusTransform from '../transforms/status';

Then in a form component you have the list of values for your dropdown using:

    statusTransform.values

Or, if you want do set a value for a new model using the first value as the default:

    statusTransform.values[0]

See the [Enum Attributes][Enum-Attributes] cookbook page for an use case for an enum type. 