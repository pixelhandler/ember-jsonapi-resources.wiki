## Problem

Your Resource is persisted with a database that supports Enum types and your
API service application supports using Enum attributes on your model, yet
JavaScript does not. You would like to support storing a value that your API
references as a key yet stores a human readable value for the enum.

## Solution

When using the JSONAPI::Resources gem for your JSON API solution you most
likely will use Rails and Active Record.

Use an `enum` attribute for the model class, for example in a Ruby on Rails
app you model may use:

```ruby
class Game < ActiveRecord::Base
  enum status: {
    active: 'Active',
    inactive: 'Inactive'
  }
  validates : status, presence: true
end
```

Your migration may include some SQL, like so:

```ruby
class CreateGames < ActiveRecord::Migration
  def up
    execute <<-SQL
      CREATE TYPE status AS ENUM ('Active', 'Inactive');
    SQL

    enable_extension 'uuid-ossp' unless extension_enabled?('uuid-ossp')
    create_table :games, id: :uuid, default: 'uuid_generate_v4()' do |t|
      t.string :name
      t.column 'status', :status
      t.timestamps null: false
    end
  end

  def down
    drop_table :games

    execute <<-SQL
      DROP TYPE status;
    SQL
  end
end
```

The JSONAPI::Resource for serialization:

```ruby
module Api
  module V1
    class GameResource < JSONAPI::Resource
      attributes :name, :status
      key_type :uuid
    end
  end
end
```

Now your API will send the `status` attribute as snake_case and store your
`enum` type Capitalized - `active: 'Active', inactive: 'Inactive'`

Your JavaScript (Ember) application will need to use a human readable value
for the `status` attribute of your resource. (In this case the lowercase
value would work but imagine if the keys were snake case and the stored
values used multiple words.)

Create a Map like utility class that can lookup a value for an object.
Here is an example I use:

**utils/transform-map.js**

```js
import { isBlank, isType } from 'ember-jsonapi-resources/utils/is';

/**
  Abstract class to transform mapped data structures

  @class TransformMap
**/
export default class TransformMap {

  /**
    @method constructor
    @param {Object} [map] created with `null` as prototype
  **/
  constructor(map) {
    this.map = map;
    this.keys = Object.keys(map);
    let inverse = Object.create(null);
    let values = [];
    let entries = [];
    let pair;
    for (let key in map) {
      values.push(map[key]);
      inverse[map[key]] = key;
      pair = Object.create(null);
      entries.push([key, map[key]]);
    }
    Object.freeze(inverse);
    this.values = values;
    this.inverse = inverse;
    this.entries = entries;
  }

  /**
    @method lookup
    @param {String} [value]
    @parm {String} [use='keys'] keys or values
    @return {String|Null} [value] name or null
  */
  lookup(value, use = 'keys') {
    if (isBlank(value) || value === '') {
      value = null;
    } else if (isType('string', value)) {
      if (this[use].indexOf(value) > -1) {
        if (use === 'keys') {
          value = this.map[value];
        } else if (use === 'values') {
          value = this.inverse[value];
        }
      }
    }
    return (value) ? value : null;
  }
}
```

I like to create utility objects that I can use as constants in my app. 
Here is a util for the `status` keys/values:

**utils/constants/status**

```js
// Map of status enum values
let map = Object.create(null);
map.active = 'Active';
map.inactive = 'Inactive';
Object.freeze(map);

export default map;
```

And use the `status` constant when extend the TransformMap class in
a Transform:

**transforms/status**

```js
import TransformMap from 'your-app/utils/transform-map';
import STATUS_ENUM from 'your-app/utils/constants/status';

/**
  @class TransformStatusAttribute
  @extends TransformMap
  @constructor
*/
class TransformStatusAttribute extends TransformMap {

  /**
    @method serialize
    @param {String} [status] name
    @return {String|Null} [status] name or null
  */
  serialize(status) {
    return this.lookup(status, 'values');
  }

  /**
    @method deserialize
    @param {String} [status] name
    @return {String|Null} [status] name or null
  */
  deserialize(status) {
    return this.lookup(status);
  }
}

let statusTransform = new TransformStatusAttribute(STATUS_ENUM);

export default statusTransform;
```

Define a Transforms mixin to use:

```js
import Ember from 'ember';
import statusTransform from 'pipeline-app/transforms/active-status';

/**
  @class TransformsMixin
*/
export default Ember.Mixin.create({

  /**
    @method serializeStatusAttribute
    @param {Date|String} [status]
    @return {String|Null} [status] value for JSON payload, or null
  */
  serializeStatusAttribute(status) {
    return statusTransform.serialize(status);
  },

  /**
    @method deserializeStatusAttribute
    @param {String} [status]
    @return {String|Null} [status] value from JSON payload, or null
  */
  deserializeStatusAttribute(status) {
    return statusTransform.deserialize(status);
  }
});
```

See the [Transforms](Transforms) page for details on how the serializer uses
transform utilities you define. The serializer expects a specific convention
for method names to (de)serialize attributes.

## Discussion

Rather than using Transforms only for data (de)serialization, transform modules
can be use to enforce custom data types in your client application like your
API server does with it's database, specifically Enum types.

In this example the Rails backend communicates enum data values as strings, in
snake_case. And, the Ember application presents those data values in a human
readable format; the same format that the database stores the values. There is
some duplication in defining the types on both the backend and in the client
application in order to provide consistency where representing the custom types.