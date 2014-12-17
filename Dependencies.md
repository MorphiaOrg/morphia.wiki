# Dependencies

Morphia depends on the following third party JARs:
- The [MongoDB Java driver](http://github.com/mongodb/mongo-java-driver/downloads) (see the required version for each [Morphia release](ReleaseNotes))
- Optional (but needed if you use Maven)
    - [CGLib](http://sourceforge.net/projects/cglib/files/)
    - [ProxyToys](http://proxytoys.codehaus.org/download.html)

If you use [Maven](http://maven.apache.org) to build your project, it will automatically download all dependencies for you.

# Including Morphia (in your project)

## Manually

Add the dependencies above to your classpath and compile.

## Through Maven

If you use Maven to manage your project, you can declare morphia as a dependency:

```xml
<dependency>
	<groupId>org.mongodb.morphia</groupId>
	<artifactId>morphia</artifactId>
	<!-- See https://github.com/mongodb/morphia/releases for the latest version -->
	<version>0.109</version>
</dependency>

<!-- Optional Jars (for certain features) but required by maven for building. -->
<dependency>
	<groupId>cglib</groupId>
	<artifactId>cglib-nodep</artifactId>
	<version>[2.1_3,)</version>
	<type>jar</type>
	<optional>true</optional>
</dependency>
<dependency>
	<groupId>com.thoughtworks.proxytoys</groupId>
	<artifactId>proxytoys</artifactId>
	<version>1.0</version>
	<type>jar</type>
	<optional>true</optional>
</dependency>
```

## From Source

You can check out from github and build it yourself. You will need [Maven](http://maven.apache.org) for this. After you've
[checked out](https://github.com/mongodb/morphia.git) the project, change into the morphia directory, and run `mvn install`
(**Note**: Will need to have Mongo running locally for the tests to pass).