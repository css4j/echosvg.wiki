If you are managing your classpath manually, instead of using the dependency automation provided by tools like Gradle or Maven, you may find useful to build a _uber jar_ which is a bundle of EchoSVG (or specific modules of it) plus all of its dependencies. Several of those jars are available from the [Releases](https://github.com/css4j/echosvg/releases) downloads, but you can also create them from sources:

```java
git clone https://github.com/css4j/echosvg.git
cd echosvg
./gradlew uberjar
```

The jar file shall be available at `echosvg-all/build/libs/echosvg-all-<version>-alldeps.jar`.

However, that archive is big and you may only want the classes that are needed to run a specific module. In that case, run:
```shell
./gradlew <subproject-name>-jar-with-deps
```
and the archive shall be available at `<subproject-name>/build/libs/<subproject-name>-<version>-with-deps.jar`.

For example, to create an _all-deps_ jar for `echosvg-svggen`:
```shell
./gradlew echosvg-svggen-jar-with-deps
```
and the it will be located at `echosvg-svggen/build/libs/echosvg-svggen-<version>-with-deps.jar`.

Note that if you execute
```shell
./gradlew echosvg-all-jar-with-deps
```
the resulting jar should be identical to `echosvg-all-<version>-alldeps.jar`.

<br/>

_Note: please do **not** use a uber jar if your project is a library or there are downstream projects that depend on it._