## NoSQL Database
Unlike SQL databases, NoSQL databases contain all information in one record versus multiple tables.The document is not structured, it is pure JSON. Storing, retrieving, updating, and deleting the data in your JSON objects. These document databases are useful for "Read-Heavy" usage and frequent aggregations.

### NoSQL Data Modeling
Work backwards when data modeling for NoSQL. Figure out the data that you need, not what is available. You have the option of creating as many documents as you need to shape your data for different purposes. 

## ORM - Mongoose
**ORM** - Object Relation Mapping
Mongoose is an ORM that allows for easily interfacing with a MongoDB and structuring its data. It's 2 primary functionalities are:
1. **Schema** - define rules to structure your data
2. A large multitude of **CRUD methods** to easily work with and manipulate the NoSQL data.

### Mongoose "Schema"
```
const players = mongoose.Schema({
  name: { type: String, required: true },
  position: { type: String, required: true, uppercase: true, enum: ['P', 'C', '1B', '2B', '3B', 'SS', 'LF', 'RF', 'CF'] },
  throws: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  bats: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  team: { type: String, required: true },
});
```

### Mongoose Built-In CRUD Methods (small selection of)
```
 let newRecord = new schema(record);
    return newRecord.save();

    schema.findOneByIdAndDelete(id);

    schema(findById(id));
```
[Moongoose () constructor & method](https://mongoosejs.com/docs/api/mongoose.html)

[Schema() constructor & methods](https://mongoosejs.com/docs/api/schema.html)

[Connection() database & methods](https://mongoosejs.com/docs/api/connection.html)

[Document() methods](https://mongoosejs.com/docs/api/document.html)

[Model() class & methods](https://mongoosejs.com/docs/api/model.html)

[Query() constructor & methods](https://mongoosejs.com/docs/api/model.html)

[Aggregate() constructor & methods](https://mongoosejs.com/docs/api/aggregate.html)

[SchemaType() constructor & methods](https://mongoosejs.com/docs/api/schematype.html)

[VirtualType() constructor & methods](https://mongoosejs.com/docs/api/virtualtype.html)