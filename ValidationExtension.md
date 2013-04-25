#Introduction

This is a simple extension to Morphia to process JSR303 Validation Annotations.

#Using
Add this at the start of your application (or wherever you create your morphia instances).

```java
new ValidationExtension(morphia);
```

###Example

Here is a simple example using (as an example) Hibernate validation:

```java
...
import org.hibernate.validator.constraints.Email;
...

@Entity
public class Userlike {
	@Id ObjectId id;
	@Email String email;
}

```

#Implementation

This is a lightweight wrapper around the JSR303 API. It installs a simple global entity interceptor which listens to all [life-cycle methods](LifecycleMethods) needed for validation. You can use any implementation of JSR303 by just adding it to the classpath.

You can look at the code [here](http://code.google.com/p/morphia/source/browse/trunk/validation/src/main/java/com/google/code/morphia/validation/MorphiaValidation.java).

##Dependencies

###Manual
- [Hibernate Validation](http://www.hibernate.org/subprojects/validator.html)(4.1.0)

###Maven
- If you use Maven2 to manage your project, you can reference Morphia as a dependency.
    - Repo: `http://morphia.googlecode.com/svn/mavenrepo/`
    - Project Settings: 
```xml
<dependency>
	<groupId>com.google.code.morphia</groupId>
	<artifactId>validation</artifactId>
	<version>0.99</version>
</dependency>
```