#Dependencies

Morphia depends on the following third party JARs:
- The [MongoDB java driver](http://github.com/mongodb/mongo-java-driver/downloads) (see the required version for each [Morphia Release](ReleaseNotes)
- Optional (but needed if you use Maven)
    - [CGLib](http://sourceforge.net/projects/cglib/files/)
    - [ProxyToys](http://proxytoys.codehaus.org/download.html)

If you use [Maven2](http://maven.apache.org) to build your project, it will automatically download all dependencies for you.

#Including Morphia (in your project)

##Manually

Add the dependencies above to your class-path and compile.

##Through Maven

- If you use Maven2 to manage your project, you can reference Morphia as a dependency.
- Repo: `http://morphia.googlecode.com/svn/mavenrepo/`
- Project Settings: 

```xml
<dependency>
	<groupId>com.google.code.morphia</groupId>
	<artifactId>morphia</artifactId>
	<version>###</version>
</dependency>
<!-Optional Jars (for certain features) but required by maven for bulding. -->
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

##From Source

You can check out from subversion and build it yourself. You will need [Maven2](http://maven.apache.org) for this. After you've [checked out](http://code.google.com/p/morphia/source/checkout) the project, change into the morphia directory, and run `mvn install` (**Note**: Will need to have Mongo running locally for the tests to pass).