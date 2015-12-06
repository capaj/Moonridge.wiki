One of the most problematic areas a developer has to solve when writing a web app is authentication and authorization. Moonridge helps you by automatically assigning every document to an owner.
Every schema that you register within Moonridge [is extended](https://github.com/capaj/Moonridge/blob/master/mr-server-model.js#L27) with an `owner` field.
This field is assigned with a reference any time an authorized user creates an entity. That way, an ownership of a model is something you don't have to worry about. It is vital to secure your database with appropriate access rights and having an owner is vital part of achieving that.

So all you have to do to get a author of an entity in your DB is to populate it with `owner`.
Moonridge by default lets a user see al his documents, no matter the authorization.