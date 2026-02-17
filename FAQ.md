## API

### Can EchoSVG generate PDF images?

No, and neither does Batik. Apache FOP does produce PDF images and depends on Apache Batik, which in turn has an undeclared runtime dependency on FOP:
```java
Class.forName("org.apache.fop.svg.PDFTranscoder");
```
You could use EchoSVG to generate richer SVG than Batik can, and then use FOP to produce the PDF images, but that would mean carrying both EchoSVG and Batik in your application (and be limited to Batik's transcoding abilities).

<br/>

### Can I render an SVG image that is inlined inside an HTML document?

If you use a transcoder that inherits from the `XMLAbstractTranscoder` class, you can. In version 1.x you have to set the following hints (not in version 2.x):

```java
transcoder.addTranscodingHint(XMLAbstractTranscoder.KEY_DOCUMENT_ELEMENT_NAMESPACE_URI,
    "http://www.w3.org/1999/xhtml");
transcoder.addTranscodingHint(XMLAbstractTranscoder.KEY_DOCUMENT_ELEMENT, "html");
```

The first SVG element found is used as the new root, although you can pick a specific `svg` element if you use the [`KEY_SVG_SELECTOR` transcoding hint](https://github.com/css4j/echosvg/wiki/Transcoding#key_svg_selector).

You could also use the [`CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper) which works similarly.

In the rest of the old API, you can't (please see [#40](https://github.com/css4j/echosvg/issues/40)). You have to import the SVG subtree into a new SVG DOM document.

<br/>

### Exception: `Root element namespace does not match that requested`

See above, you have to appropriately set the `KEY_DOCUMENT_ELEMENT_NAMESPACE_URI` and `KEY_DOCUMENT_ELEMENT` hints.

_Note: this should not be a problem in version 2.0 and higher._

<br/>

### Exception: `NoClassDefFoundError: io/sf/carte/doc/style/css/nsac/Parser`

This arises when your build process does not use the provided dependency metadata, and you do not have [css4j](https://github.com/css4j/css4j/releases) in your classpath or modulepath.

You may want to consider using one of the [fat jars](https://github.com/css4j/echosvg/wiki/Uber-Jar) that this project provides, like `echosvg-transcoder-svg-<version>-with-deps.jar` or even the full `echosvg-all-<version>-alldeps.jar`.

Look at the downloads provided at the [Releases](https://github.com/css4j/echosvg/releases) page.

<br/>

### Exception: `NoClassDefFoundError: io/sf/carte/doc/xml/dtd/DefaultEntityResolver`

This happens when your build process does not use the provided dependency metadata, and you do not have [xml-dtd](https://github.com/css4j/xml-dtd/releases) in your classpath or modulepath.

You may want to consider using one of the [fat jars](https://github.com/css4j/echosvg/wiki/Uber-Jar) that this project provides, like `echosvg-transcoder-svg-<version>-with-deps.jar` or even the full `echosvg-all-<version>-alldeps.jar`.

Look at the downloads provided at the [Releases](https://github.com/css4j/echosvg/releases) page.

<br/>

## Android

### Does it run on Android?

EchoSVG uses the `java.awt` package which is not available on Android. Although a library like [android-awt](https://github.com/andob/android-awt) may be used, this project is unaware of anyone succeeding. Also, a parser-related issue has been reported.

<br/>

## CSS

### Can I set CSS properties from Java code?

EchoSVG implements part of the CSS Object Model, and allows programmatic manipulation of CSS style sheets.

If you want to use a more powerful CSS OM, you may want to pre-process your document with [css4j](https://css4j.github.io/) first, then feed it to EchoSVG.

<br/>

### Does this project support [Houdini's Typed OM](https://www.w3.org/TR/css-typed-om-1/)?

Version 1.x uses the old (and deprecated) `CSSValue` API, while 2.x is a first transition towards Typed OM. In 2.x you can use the Typed OM API from both Java and document-embedded Javascript scripts. Your scripts won't be 100% compatible with browsers though (more work is required for that).

<br/>

## Java platform

### Can I run EchoSVG on Java 8?

Yes both 1.x and 2.x run on Java 8, although the forthcoming version 3.0 shall remove support for version 8, requiring 11 or later. There are no plans to remove support for Java 11.

<br/>

## SVG Basics

### How do I scale part of an image?

The following tutorials may help:

- ["SVG Viewport and viewBox (For Complete Beginners)" by K. Bracey](https://webdesign.tutsplus.com/svg-viewport-and-viewbox-for-beginners--cms-30844t)
- ["SVG Viewport and View Box" by J. Jenkov](https://jenkov.com/tutorials/svg/svg-viewport-view-box.html)
- ["Understand the SVG Viewbox" by P. Ryan](https://www.digitalocean.com/community/tutorials/svg-svg-viewbox) (Oriented to browsers and Javascript)

As well as the MDN reference for the `viewBox`: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/viewBox

<br/>

## Distribution

### Is this project available from Maven Central?

No it is not, as its maintainer [does not accept Maven Central's Terms of Use](https://groups.google.com/g/css4j/c/op5jIoINb3M/m/IiiN-LfkDAAJ) (see [issue #95](https://github.com/css4j/echosvg/issues/95)). The distribution is through the [css4j Maven repository](https://css4j.github.io/maven/) instead.

Submitting to Central is like giving a blank check to the company that runs it, with retroactive acceptance of future changes in the terms of artifact distribution.

<br/>

## Licensing

### Why didn't you keep Batik's `org.apache` package names?

Only software coming from the Apache Software Foundation (ASF) source repositories can be used in `org.apache` packages. If you look at the point 6 of the ASF license 2.0:

>   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

The term "Apache" is a registered trademark by the ASF (registration number 5906264) and can only be used for attribution. "Apache Batik" is a product name and similar considerations apply.

<br/>

### Can I submit code from EchoSVG to the Apache Batik project?

No you cannot. Submitting code to any Apache Software Foundation (ASF) project implies assigning the copyright to the ASF. Instead, EchoSVG uses a [Developer Certificate of Origin](https://github.com/css4j/echosvg/blob/master/DeveloperCertificateOfOrigin.txt) copyright model, so contributors keep their copyright.

You cannot assign to the ASF the copyright that you do not own.

<br/>

## Modules

### Where are the write adapters like `PNGTranscoderInternalCodecWriteAdapter`?

The `codec` and `transcoder` jar files were a bit entangled in Apache Batik, as they have a runtime circular dependency. And this often confused people, see:

- https://stackoverflow.com/questions/45239099/apache-batik-no-writeadapter-is-available
- https://bz.apache.org/bugzilla/show_bug.cgi?id=44682

What's worse, in Batik a third module silently depends on `codec` at runtime but doesn't declare that in the POM, so in the end the circularity involves three modules.

To fix that mess, in EchoSVG the `WriteAdapter` implementations were moved from `echosvg-codec` to the `transcoder.image` package of `echosvg-transcoder`.

<br/>

### Can I have EchoSVG and Apache Batik in the same classpath?

Yes, but in your build you have to configure exclusions for the `xml-apis-ext` (EchoSVG provides an improved replacement) and `xml-apis` artifacts, also add the `org.w3c.css:sac` artifact.

In Apache Maven:

```xml
<dependency>
    <groupId>org.apache.xmlgraphics</groupId>
    <artifactId>batik-transcoder</artifactId>
    <version>1.19</version>
    <scope>compile</scope>
    <exclusions>
        <exclusion>
            <!-- Already available from java.xml -->
            <groupId>xml-apis</groupId>
            <!-- Use EchoSVG dependencies instead of xml-apis-ext -->
            <artifactId>xml-apis-ext</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.apache.xmlgraphics</groupId>
    <artifactId>batik-codec</artifactId>
    <version>1.19</version>
    <scope>compile</scope>
    <exclusions>
        <exclusion>
            <!-- Already available from java.xml -->
            <groupId>xml-apis</groupId>
            <!-- Use EchoSVG dependencies instead of xml-apis-ext -->
            <artifactId>xml-apis-ext</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<!-- Needed due to xml-apis-ext exclusion -->
<dependency>
    <groupId>org.w3c.css</groupId>
    <artifactId>sac</artifactId>
    <version>1.3</version>
</dependency>
```

In Gradle:

```groovy
dependencies {
    // Other dependencies go here

    implementation ('org.apache.xmlgraphics:batik-transcoder:1.19') {
        // Already available from java.xml
        exclude group: 'xml-apis', module: 'xml-apis'
        // Use EchoSVG dependencies instead
        exclude group: 'xml-apis', module: 'xml-apis-ext'
    }
    implementation ('org.apache.xmlgraphics:batik-codec:1.19') {
        // Already available from java.xml
        exclude group: 'xml-apis', module: 'xml-apis'
        // Use EchoSVG dependencies instead
        exclude group: 'xml-apis', module: 'xml-apis-ext'
    }
    implementation 'org.w3c.css:sac:1.3' // Required due to xml-apis-ext exclusion
}
```
The API dependencies that EchoSVG uses not only are properly modularized, they also support modern SVG and CSSOM interfaces while being compatible with the old `xml-apis-ext`.

<br/>

## Security

### My security scanner claims an XXE vulnerability in `SAXDocumentFactory.java`

It is a false positive. The security scanner expects a feature like [`load-external-dtd`](https://xerces.apache.org/xerces2-j/features.html#nonvalidating.load-external-dtd) or `disallow-doctype-decl` being used, however [those configurations lead to data loss](https://css4j.github.io/resolver.html) when XML entities are used.

EchoSVG uses the [xml-dtd](https://github.com/css4j/xml-dtd/) resolver as described in the aforementioned post.

<br/>

## Examples

### Any example of a project that uses EchoSVG?

Yes there are several open source projects that use EchoSVG, and [Carte](https://github.com/css4j/carte) is a relatively simple one that you could look at (see [SVGtoRaster.java](https://github.com/css4j/carte/blob/master/carte/src/io/sf/carte/image/SVGtoRaster.java)).

For a much simpler example, see [EchoSVGTest.java](https://github.com/css4j/css4j.github.io/blob/master/src/examples/java/io/sf/carte/example/EchoSVGTest.java).