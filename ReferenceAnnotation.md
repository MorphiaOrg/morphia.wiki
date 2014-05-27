# Referencing Objects

Mongo references are references from one document (object) to another within the database. Consider the following classes:

```java
public class BlogEntry {

    private String title;
    private Date publishDate;
    private String body;

    private Author author;

    // optional getters and setters
}

...

public class Author {

    private String username;
    private String fullName;
    private String emailAddress;

    // optional getters and setters
}
```

The question here is: _How do we annotate the author field in BlogEntry?_ We could of course use the `@Embedded` annotation,
but that does not make sense here, since we don't want to store the Author with every BlogEntry instance. Instead we want multiple blog
entries to reference a single Author document in Mongo.

For this case we use the `@Reference` annotation:

```java
import org.bson.types.ObjectId;
import org.mongodb.morphia.annotations.Entity;
import org.mongodb.morphia.annotations.Embedded;
import org.mongodb.morphia.annotations.Id;
import org.mongodb.morphia.annotations.Reference;
import org.mongodb.morphia.annotations.Property;

@Entity
public class BlogEntry {

    @Id
    private ObjectId id;

    private String title;
    private Date publishDate;
    private String body;

    @Reference
    private Author author;

    // optional getters and setters
}

...

@Entity
public class Author {

    @Id
    private ObjectId id;

    private String username;
    private String fullName;
    private String emailAddress;

    // optional getters and setters
}
```

One very important thing to mention when working with references: _The referenced object must have been saved in Mongo before saving
the object referencing it._

This makes sense, really. In terms of the example above, it means that you must already have an Author in the database before you can
create a BlogEntry.

By default, Morphia uses the field name as the value name in Mongo. This can be overridden by specifying a name on the `@Reference`
annotation:

```java
    @Reference("blog_authors")
    private List<Author> authors;
```