#Introduction

This is a simple extension to Morphia to redirect logging to SFL4J.

#Using
Add this at the start of your application. It is done once, statically.

```java
MorphiaLoggerFactory.registerLogger(SLF4JLoggerImplFactory.class);
```

##Dependencies

###Manual
- [SLF4J](http://www.slf4j.org)

###Maven
- If you use Maven2 to manage your project, you can reference Morphia as a dependency.
 - Project Settings: 
```xml
<dependency>
        <groupId>com.google.code.morphia</groupId>
        <artifactId>morphia-logging-slf4j</artifactId>
        <version>###</version>
</dependency>
```