Moonridge is a framework aimed at rapidly developing single-page-applications without a need to write REST api. You can write most of your data manipulation on the frontend, so your backend can really be a thin layer between DB and SPA.

Moonridge will create it's own api for your from Mongoose schemas.
So you provide schemas and rules on the backend, then use a client library to do your CRUD operations on the Moonridge models.

How does a schema look like?
Here are a few examples:
```javascript
var schema = {
		creation_date: { type: Date, default: Date.now },
		cleared_date: { type: Date},
		cleared_by: { type: Schema.Types.ObjectId, ref: 'user'},
		loc: { type: [Number], index: '2dsphere', required: true},
		notoriety: { type: Number, default: 1},
		photos: { type: [Number], default: []}
	}

```
Then model is registered:
```javascript
var Schema = require('mongoose').Schema;

module.exports = function (MR) {

	var poo = MR.model('poo', schema, {
		permissions: {
			C: 0,
			R: 0,
			U: 5,
			D: 5
		},
		schemaInit: function (schema) {
			schema.index({ creation_date: 1, loc: 1 }, { unique: true, dropDups: true });
		}

	});

	return poo;
};
```

Finally you can get the model on your frontend and use it:
```javascript
TODO
```
