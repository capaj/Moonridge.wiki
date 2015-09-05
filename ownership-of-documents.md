Every schema that you register within Moonridge [is extended](https://github.com/capaj/Moonridge/blob/master/mr-server-model.js#L27) with an `owner` field.
This field is assigned with a reference any time an authorized user creates an entity. That way, an ownership of a model is something you don't have to worry about-it is taken care of.

So all you have to do to get a author of an entity in your DB is to populate it with `owner`.