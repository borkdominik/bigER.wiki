The MongoDB export uses a new database and creates a new collection for each entity and relationship from the ER model. The collections further specify a JSON schema that can be used for validation, with attributes mapped to properties and datatypes used as `bsonType`. See [JSON Schema](https://json-schema.org/) and the [MongoDB Manual on JSON Schema Validation](https://www.mongodb.com/docs/manual/core/schema-validation/specify-json-schema/#specify-json-schema-validation) for more information.

## Examples

*ER Model*

```
erdiagram BasicExample

entity E1 {
    a1: int key
    a2: string
}
entity E2 {
    a3: int key
    a4: double
}
relationship R1 {
    E1[1] -> E2[N] 
}
```

*MongoDB Export*

```js
use("BasicExample");

db.createCollection("E1", {
    validator: {
        $jsonSchema: {
	    bsonType: "object",
	    title: "E1 (Entity) Object Validation",
	    required: [ "a1" ],
	    properties: {
                a1: {
		    bsonType: "int"
	    },
                a2: {
		    bsonType: "string"
		}
	    }
	}
    }
});
db.createCollection("E2", {
    validator: {
        $jsonSchema: {
            bsonType: "object",
	    title: "E2 (Entity) Object Validation",
	    required: [ "a3" ],
	    properties: {
	        a3: {
		    bsonType: "int"
	        },
		a4: {
		    bsonType: "double"
		}
	    }
	}
    }
});
db.createCollection("R1", {
    validator: {
	$jsonSchema: {
	    bsonType: "object",
	    title: "R1 (Relationship) Object Validation",
	    required: [ "a1", "a3" ],
	    properties: {
		a1: {
		    bsonType: "int",
		},
		a3: {
		    bsonType: "int",
		},
	    }
	}
    }
});
```

After executing the generated code on a running MongoDB instance, documents can be added to the collections using, e.g., [MongoDB Shell `mongosh`](https://www.mongodb.com/docs/mongodb-shell/#mongodb-shell--mongosh-) or the [MongoDB VS Code extension](https://marketplace.visualstudio.com/items?itemName=mongodb.mongodb-vscode). 

✅ *Valid*

```
db.getCollection('E1').insertOne({
    a1: 123,
    a2: "Text"
});
```

❌ *Invalid*
```
db.getCollection('E1').insertOne({
    a1: 123,
    a2: 123
});
```