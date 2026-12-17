# EchoSVG

EchoSVG is a fork of Apache Batik, a Java based toolkit for applications which handle images in the Scalable Vector Graphics (SVG) format for various purposes, such as viewing, generation or manipulation.

This project is a vast improvement over Batik.

<br/>

## SVG support

Like Batik, EchoSVG is built on [SVG 1.1](https://www.w3.org/TR/SVG11/) although also supports part of the (deprecated) [SVG 1.2](https://www.w3.org/TR/SVG12/) specification, and has partial support of [SVG2](https://www.w3.org/TR/SVG2/) (like geometry properties or the namespaceless `href` attribute).

<br/>

## CSS support

EchoSVG supports most of modern CSS:

- [Level 4 CSS selectors](https://www.w3.org/TR/selectors-4/).
```css
text:nth-child(-n + 3) {
  font: 14pt var(--my-font);
}
```

- [Level 4 colors](https://www.w3.org/TR/css-color-4/) (including colors with alpha channel) as well as [relative colors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors/Relative_colors) and [`color-mix()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix) from Level 5. Not only you can transcode SVG to an image with an embedded color profile, but also generate SVG with colors of arbitrary color spaces via `SVGGraphics2D`.

```css
fill: color(display-p3 .4 .25 .11 / .8);
```

- Custom properties ([`var()` function](https://developer.mozilla.org/en-US/docs/Web/CSS/var)).
```css
fill: var(--my-color, blue);
```

- The [`@property` rule](https://developer.mozilla.org/en-US/docs/Web/CSS/@property) (registered custom properties).
```css
@property --my-length {
  syntax: "<length>";
  inherits: true;
  initial-value: 4px;
}
```

- [`@supports` rules](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports).
```css
@supports (color: oklch(67% 0.18 270)) {
  g {
    --my-color: oklch(45% 0.3 264);
    --my-stroke-width: calc(1px + var(--my-length));
  }
}
```

- Conditional [`@import` rules](https://developer.mozilla.org/en-US/docs/Web/CSS/@import) (with `supports` conditions).

- Level 4 Media Queries, including the [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme) media feature. You can match the different media queries through transcoding hints like [`KEY_PREFERS_COLOR_SCHEME`](https://github.com/css4j/echosvg/wiki/Transcoding#key_prefers_color_scheme), [`KEY_MEDIA`](https://github.com/css4j/echosvg/wiki/Transcoding#key_media) or [`KEY_WIDTH`](https://github.com/css4j/echosvg/wiki/Transcoding#key_width-key_height).
```css
@media screen and (300px < width <= 1000px) and (prefers-color-scheme: light) {
  text.myclass {
    font-size: calc(var(--my-FontSize) + 2pt);
  }
}
```
See also other hints that are used in Media Queries, like [`KEY_RESOLUTION_DPI`](https://github.com/css4j/echosvg/wiki/Transcoding#key_resolution_dpi) or [`KEY_HEIGHT`](https://github.com/css4j/echosvg/wiki/Transcoding#key_width-key_height).

- CSS nesting, like what is [shown in this test](https://github.com/css4j/echosvg/blob/v2.4/samples/tests/spec2/styling/nesting.svg?short_path=1e14158). See MDN's [Using CSS nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting/Using_CSS_nesting) for information on how to use nesting.

- The `turn`, `Q`, `vw`, `vh`, `vmin`, `vmax`, `lh`, `rlh`, `rem` and `rex` [units](https://www.w3.org/TR/css-values-4/#lengths).

- [`calc()`](https://developer.mozilla.org/en-US/docs/Web/CSS/calc) expressions, both in CSS properties/attributes and non-CSS attributes. You can write `y = "calc(30% + 2vmin)"` for example, like you'd do with modern web browsers.

- The [advanced `attr()` value](https://una.im/advanced-attr/).
```css
ellipse {
  fill: attr(data-color type(<color>), #22a);
}
```

- The `initial`, `unset` and `revert` CSS-wide keywords.

- Geometry properties.
```css
rect.cls {
  width: 200px;
  height: 150px;
}
```

For an example of the CSS that can be processed with EchoSVG, please look at this [sample test file featuring custom properties, `@supports` and level 4 `@media` rules](https://github.com/css4j/echosvg/blob/v3.0/samples/tests/spec2/styling/css3.html).

<br/>

## Java Runtime

EchoSVG 3 is compatible with Java 11 and later. If you are stuck with Java 8 please use versions 2._x_.

<br/>

## Why EchoSVG instead of Batik?

If you wonder why EchoSVG was created and which are the reasons to use it instead of Batik, please check [Why EchoSVG](https://github.com/css4j/echosvg/wiki/Why-EchoSVG).

<br/>

## Documentation

- [Migrating from Apache Batik](https://github.com/css4j/echosvg/blob/master/MIGRATING_FROM_BATIK.md)

- [Using EchoSVG in a Gradle project](https://github.com/css4j/echosvg/wiki/Gradle-Notes)

- [Using EchoSVG in a Maven project](https://github.com/css4j/echosvg/wiki/Maven-Notes)

- [Running EchoSVG from a Uber Jar](https://github.com/css4j/echosvg/wiki/Uber-Jar)

- [Transcoding basics](https://github.com/css4j/echosvg/wiki/Transcoding)

- [Transcoding SVG with `CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper)

- [Generating SVG with the `Graphics2D` API](https://github.com/css4j/echosvg/wiki/SVG-Generator)

- [Mermaid diagrams](https://github.com/css4j/echosvg/wiki/Mermaid-diagrams)

- [Security and Privacy considerations](https://github.com/css4j/echosvg/blob/master/SECURITY.md)

- [FAQ](https://github.com/css4j/echosvg/wiki/FAQ)

- API: [Online javadocs](https://carte.sourceforge.io/api/echosvg/)

<br/>

##  Licensing

The software is available under an Apache 2.0 license but some of the files in the repository are under different licenses, please read the [LICENSE](https://github.com/css4j/echosvg/blob/master/LICENSE) and [NOTICE](https://github.com/css4j/echosvg/blob/master/NOTICE) files for details. The tests use files which may have their own additional licenses, under the `samples` directory. Please look for the appropriate license files there.

<br/>

## Important Note

This project is not available from Sonatype's repository (popularly known as 'Maven Central'), as its maintainer [does not accept Sonatype's Terms of Use](https://groups.google.com/g/css4j/c/op5jIoINb3M/m/IiiN-LfkDAAJ), see also [issue #95](https://github.com/css4j/echosvg/issues/95). The project distributes its artifacts through the [css4j Maven repository](https://css4j.github.io/maven/).

Note that the Apache Software Foundation similarly claims to produce only source releases, and that they do not formally upload their artifacts to the 'Central' repository (allegedly they are uploaded by unrelated people, [see for example this comment in the Xerces issue tracker](https://issues.apache.org/jira/browse/XERCESJ-1783?focusedCommentId=17995792&page=com.atlassian.jira.plugin.system.issuetabpanels%3Acomment-tabpanel#comment-17995792)).