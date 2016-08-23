These modules are intended to be included as part of your Maven configuration.

In the `<repositories>` section of your `pom.xml`, include our repository:

```XML
  <repository>
     <id>CAST</id>
     <url>http://comp.cast.org/maven2/</url>
  </repository>
```

Then, in the `<dependencies>` section, include a stanza for each module
that you will use:

```XML
  <dependency>
    <groupId>org.cast.cwm</groupId>
    <artifactId>cwm-components</artifactId>
    <version>${cwm.version}</version>
  </dependency>
```

Either define the `${cwm.version}` variable in your POM 
or replace the contents of the `<version>` element above 
with the appropriate stable version number:

  * For Wicket 6.x, use CWM version 3.3
  * For Wicket 7.x, use CWM version 4.0 (to be released)


