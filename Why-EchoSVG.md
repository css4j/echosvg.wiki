Some people ask about the motivations for a Batik fork, and reasons to use EchoSVG instead of Batik. This document is intended to answer those questions.

<br/>

## Status of Apache Batik

The code base of Apache Batik has not seen a significant change since 2016 when the Maven build landed. And bug reports (as well as Github pull requests, since they opened their Github mirror) are being ignored unless they are related to security. You are invited to browse their [issue tracker](https://issues.apache.org/jira/projects/BATIK/issues?filter=allopenissues&orderby=created+DESC%2C+priority+DESC%2C+updated+DESC) to get an idea, almost no issues are being attended.

<br/>

### Bugs

When the maintainer of this project attempted to use Batik as a dependency for a report-printing project, an easy to fix bug immediately prevented it. The [problem was reported on JIRA](https://issues.apache.org/jira/projects/BATIK/issues/BATIK-1296) but was never attended, like many others.

Since the EchoSVG fork was started, a number of bugs were fixed. See https://github.com/css4j/echosvg/releases/ for more details.

<br/>

### Java modularity issues

Other Batik problems prevented a correct modular use, see [Script service provider metadata is at wrong module #20](https://github.com/css4j/echosvg/issues/20) which was only fixed by Batik 1.15 (released well after the fork was created), or [BATIK-1289](https://issues.apache.org/jira/projects/BATIK/issues/BATIK-1289) and its solution [#15](https://github.com/css4j/echosvg/issues/15).

EchoSVG is fully modularised.

<br/>

### Broken test suite

Batik's test suite has reproducibility and usability issues, you are encouraged to read [From Batik test suite to EchoSVG tests](https://github.com/css4j/echosvg/wiki/From-Batik-test-suite-to-EchoSVG-tests) to see how this project has improved both the testing and the library itself.

<br/>

## The fork

Once it became clear that Batik was in a semi-zombie state and it could take forever to fix the issues, the EchoSVG fork was made. It was created to serve the needs of a specific project, but has proven useful to other people too.

EchoSVG has improved Batik on many areas and, as an example of the improved reliability and specification compliance, this is a comparison of how an [SVG file](https://github.com/css4j/echosvg/blob/03fb72b6eb4ae1bcdb590e973305987d463415c3/samples/tests/spec/linking/missingRef.svg) (filled with missing references) was rendered with EchoSVG, Firefox 117 and Inkscape 1.3 (Batik is not shown because it stops normal processing after the first error):

![missingRef-3](https://github.com/css4j/echosvg/assets/38894633/a80886d4-f05a-4a2f-94e6-dbd6c965e00f)

As you see, only this library renders the document as mandated by the SVG specification. Firefox misses the text, nor does it render the left middle square gradient fully correctly. Inkscape does a bit better with the gradient at the left square but also misses the text, as well as the colors of the top figures and the pattern in the right square.

<br/>

### Mermaid diagrams

According to EchoSVG users, the [`CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper) is the only tool in any computer language, apart from the major browsers, that is able to render [Mermaid diagrams](https://mermaid.js.org/), especially those produced by [Pele](https://pele.run/). See [Mermaid diagrams](Mermaid-diagrams) in the wiki.

One example:

![Mermaid sequence background diagram](https://raw.githubusercontent.com/css4j/echosvg/v1.2.2/test-references/samples/tests/spec2/foreign/mermaid-sequence-background.png)

The EchoSVG test suite has well over a thousand tests, including a number of SVG images that Batik is unable to render.

<br/>

### New features

Apart from the bug fixes, the performance improvements and the aforementioned modular support, here is a summary of the new features in EchoSVG:

- CSS Selectors level 4.

- CSS Colors level 4, relative colors and `color-mix()` from level 5.

- The `turn`, `Q`, `lh`, `rlh`, `rem`, `rex`, `vh`, `vw`, `vmin` and `vmax` CSS length units.

- Other modern CSS (like custom properties, `@supports` rules or CSS nesting).

- Several steps towards SVG2, like geometry properties or the namespaceless `href` attribute.

- PNG codecs support ICC color profiles (applied automatically).

- Support for color profiles (even in rasterized embedded images) and new text attributes (`STRIKETHROUGH` and `UNDERLINE`) in the [`SVGGraphics2D`](https://github.com/css4j/echosvg/wiki/SVG-Generator) Generator.

- `SVGGraphics2D` [supports Java's `LinearGradientPaint` and `RadialGradientPaint`](https://github.com/css4j/echosvg/wiki/SVG-Generator#linear-and-radial-gradients).

- [Customizable SVG serialization](https://github.com/css4j/echosvg/wiki/SVG-Generator#customizable-svg-serialization) in `SVGGraphics2D`.

- Configurable compression level for PNG images in [`PNGTranscoder`](https://github.com/css4j/echosvg/wiki/Transcoding#key_compression_level) and the [SVG Generator](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.svggen/io/sf/carte/echosvg/svggen/SVGGeneratorContext.html#setCompressionLevel(java.lang.Integer)).

- Directly [transcode SVG images that are embedded in HTML documents](https://github.com/css4j/echosvg/wiki/Transcoding#transcode-svg-located-inside-an-html-file), even plain HTML ones.

- New rendering hints allow [embedding textual information](https://github.com/css4j/echosvg/wiki/Transcoding#key_keyword_text) (like copyright, author, description, etc) in rendered PNG images.

- You can specify an encoding in `TranscoderInput`.

- DOM has `matches()`, `querySelector()` and `querySelectorAll()` from the [modern DOM standard](https://dom.spec.whatwg.org/#dom-parentnode-queryselector).

- For compatibility with the latest Java versions, `CleanerThread` now shuts itself down and has gained a [shutdown()](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.util/io/sf/carte/echosvg/util/CleanerThread.html#shutdown()) method (for faster termination).

If you still have questions about the fork or why to use EchoSVG instead of Batik, please check for an existing [discussion](https://github.com/css4j/echosvg/discussions) about it, or open a new one.