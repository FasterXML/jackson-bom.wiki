## Welcome to the jackson-bom wiki!

### Gradle Module Metadata

Support for Gradle Module Metadata (GMM) was added in Jackson 2.12.

Support is enabled by adding following fragment in `pom.xml` of a component, right after opening `<project>`:

```
  <!-- This module was also published with a richer model, Gradle metadata,  -->
  <!-- which should be used instead. Do not delete the following line which  -->
  <!-- is to indicate to Gradle or any Gradle module metadata file consumer  -->
  <!-- that they should prefer consuming it instead. -->
  <!-- do_not_remove: published-with-gradle-metadata -->
```

(and before following `<modelVersion>` tag)

This will generate file

    target/publications/maven/module.json

when `mvn clean package` (or similar) is executed. This does depend on project having `jackson-base` as its parent pom,
or including similar set up for GMM maven plugin:

```
<build>
  <plugins>
    <plugin>
      <groupId>de.jjohannes</groupId>
      <artifactId>gradle-module-metadata-maven-plugin</artifactId>
      <version>0.2.0</version>
      <executions>
    </plugin>
  </plugins>
</build>
```

For verifying goodness o
