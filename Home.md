# EchoSVG

EchoSVG is a fork of Apache Batik, a Java based toolkit for applications which handle images in the Scalable Vector Graphics (SVG) format for various purposes, such as viewing, generation or manipulation.

Thanks to its usage of the [CSS4J](https://css4j.github.io/) style parser, supports [level 4 CSS selectors](https://www.w3.org/TR/selectors-4/) and RGBA color values (colors with alpha channel).

<br/>

## SVG support

Like Batik, EchoSVG is built on [SVG 1.1](https://www.w3.org/TR/SVG11/) although also supports part of the (deprecated) [SVG 1.2](https://www.w3.org/TR/SVG12/) specification.

<br/>

## CSS support

The SVG 1.1 standard is based on CSS2, however EchoSVG natively supports RGB colours with an alpha channel, as well as level 4 selectors.

And with the [`CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper), it can render many documents that use modern CSS.

<br/>

## Documentation

- [Migrating from Apache Batik](https://github.com/css4j/echosvg/blob/master/MIGRATING_FROM_BATIK.md)

- [Using EchoSVG in a Gradle project](https://github.com/css4j/echosvg/wiki/GradleNotes)

- [Using EchoSVG in a Maven project](https://github.com/css4j/echosvg/wiki/MavenNotes)

- [Transcoding SVG with `CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper)

- [FAQ](https://github.com/css4j/echosvg/wiki/FAQ)

<br/>

## Important Note

This project is not available from Maven Central, as its maintainer [does not accept Maven Central's Terms of Use](https://groups.google.com/g/css4j/c/op5jIoINb3M/m/IiiN-LfkDAAJ). This project distributes its artifacts through the [css4j Maven repository](https://css4j.github.io/maven/).