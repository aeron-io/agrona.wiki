Using Agrona with JDK 9
=======================

Gradle
------

Gradle sets the max perm gen size in its jvm arguments, this is an unrecognized option in Java 9. Currently preferred workaround according to: https://discuss.gradle.org/t/gradle-fails-to-work-with-jdk9/9193/4 is to reset the JVM Arguments, this can be done with:

```
echo "org.gradle.jvmargs=" >> ~/.gradle/gradle.properties
```

TODO: tools.jar

Module Exports
--------------

