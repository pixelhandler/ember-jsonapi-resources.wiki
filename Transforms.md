A Mixin class for methods to transform `Resource` attributes, it defines `date`
attribute methods to `serialize` and `deserialize` the date(time) to and from
ISO Format for use with `attr('date')`.

Any valid attribute type (string, boolean, number, object, array, date) can be
added to your app, just generate a transforms mixin and define other types if
needed, and use the type when defining a resource attribute, e.g. attr('array').

In the `addon/utils` folder the `TransformDateAttribute` class is defined. The
design is that a transform can be used anywhere in your application, aside for
(de)serializing JSON between client and server request and responses.