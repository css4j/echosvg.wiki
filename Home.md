# EchoSVG

EchoSVG is a fork of Apache Batik, a Java based toolkit for applications which handle images in the Scalable Vector Graphics (SVG) format for various purposes, such as viewing, generation or manipulation.

Supports [level 4 CSS selectors](https://www.w3.org/TR/selectors-4/) and [level 4 colors](https://www.w3.org/TR/css-color-4/) (including colors with alpha channel), as well as many other improvements over Batik.

<br/>

## SVG support

Like Batik, EchoSVG is built on [SVG 1.1](https://www.w3.org/TR/SVG11/) although also supports part of the (deprecated) [SVG 1.2](https://www.w3.org/TR/SVG12/) specification and a few bits of [SVG2](https://www.w3.org/TR/SVG2/) (like the namespaceless `href` attribute).

<br/>

## CSS support

The SVG 1.1 standard is based on CSS2, however EchoSVG supports level 4 colors (albeit with gamut mapping to the sRGB color space), as well as level 4 selectors.

And with the [`CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper), it can render many documents that use modern CSS. For an example of the CSS that can be processed with EchoSVG, please look at this [sample test file featuring custom properties, `@supports` and level 4 `@media` rules](https://github.com/css4j/echosvg/blob/v1.0.1/samples/tests/spec2/styling/css3.html).

<br/>

## Java Runtime

EchoSVG is compatible with Java 8 and later, although `module-info` files are provided for modular JDKs.

<br/>

## Why EchoSVG instead of Batik?

If you wonder why EchoSVG was created and which are the reasons to use it instead of Batik, please check [Why EchoSVG](https://github.com/css4j/echosvg/wiki/Why-EchoSVG).

<br/>

## Documentation

- [Migrating from Apache Batik](https://github.com/css4j/echosvg/blob/master/MIGRATING_FROM_BATIK.md)

- [Using EchoSVG in a Gradle project](https://github.com/css4j/echosvg/wiki/Gradle-Notes)

- [Using EchoSVG in a Maven project](https://github.com/css4j/echosvg/wiki/Maven-Notes)

- [Using EchoSVG from a Uber Jar](https://github.com/css4j/echosvg/wiki/Uber-Jar) (not recommended)

- [Transcoding basics](https://github.com/css4j/echosvg/wiki/Transcoding)

- [Transcoding SVG with `CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper)

- [Generating SVG with the `Graphics2D` API](https://github.com/css4j/echosvg/wiki/SVG-Generator)

- [Security and Privacy considerations](https://github.com/css4j/echosvg/blob/master/SECURITY.md)

- [FAQ](https://github.com/css4j/echosvg/wiki/FAQ)

- API: [compressed javadoc archive](https://github.com/css4j/echosvg/releases/download/v1.0.1/echosvg-modular-javadocs-1.0.1.7z) (please use the [7-zip archiver](https://www.7-zip.org/) to uncompress)

- API: [Online javadocs](https://carte.sourceforge.io/api/echosvg/)

<br/>

##  Licensing

The software is available under an Apache 2.0 license but some of the files in the repository are under different licenses, please read the [LICENSE](https://github.com/css4j/echosvg/blob/master/LICENSE) and [NOTICE](https://github.com/css4j/echosvg/blob/master/NOTICE) files for details. The tests use files which may have their own additional licenses, under the `samples` directory. Please look for the appropriate license files there.

<br/>

## Important Note

This project is not available from Maven Central, as its maintainer [does not accept Maven Central's Terms of Use](https://groups.google.com/g/css4j/c/op5jIoINb3M/m/IiiN-LfkDAAJ), see also [issue #95](https://github.com/css4j/echosvg/issues/95). The project distributes its artifacts through the [css4j Maven repository](https://css4j.github.io/maven/).