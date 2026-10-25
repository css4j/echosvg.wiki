# Apache Maven Notes

## Using EchoSVG from a Maven project

This project is [not posted to Maven Central](https://github.com/css4j/echosvg/issues/95), so you have to use a different Maven repository, for example you could configure css4j's repository in your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>css4j</id>
        <name>CSS4J repository</name>
        <url>https://css4j.github.io/maven/</url>
    </repository>
</repositories>
```

and then:

```xml
<!-- This artifact is not in Maven Central -->
<dependency>
    <groupId>io.sf.carte</groupId>
    <artifactId>echosvg-transcoder</artifactId>
    <version>${echosvg.version}</version>
</dependency>
```
or

```xml
<!-- This artifact is not in Maven Central -->
<dependency>
    <groupId>io.sf.carte</groupId>
    <artifactId>echosvg-all</artifactId>
    <version>${echosvg.version}</version>
</dependency>
```
