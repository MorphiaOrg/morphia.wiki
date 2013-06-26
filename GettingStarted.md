#Getting Started

You will need Java SE 5 or higher. You will also need access to a Mongo database (http://mongodb.org). Please take a look at the rest of
the [Dependencies](Dependencies).

This will consist of a few code snippets to get you going!

### Writing your first Entity
```java
@Entity
public class MyEntity {
  @Id ObjectId id;
  String name;
}
```

### Initialize Morphia/Mongo
```java

Datastore ds = new Morphia().createDatastore("myDB"); //best to use (Mongo, String) method, where Mongo is a singleton.

//at application start map classes before calling with morphia map* methods
ds.ensureIndexes(); //creates indexes from @Index annotations in your entities
ds.ensureCaps(); //creates capped collections from @Entity
```

### Saving
```java
MyEntity e = ...;
ds.save(e);
```

### Querying

```java
MyEntity e = ds.find(MyEntity.class).get(); //get the first one by type
MyEntity e = ds.find(MyEntity.class).field("name").equal("someName").get(); //get the first one where name = "someName"
```

### Datastore

The datastore represents a wrapper around the basic mongodb operations (find, save, delete). For each operation you can specify the class
type you are working with and parameters to the operation.

For more examples, see the [Datastore](Datastore) page.ls