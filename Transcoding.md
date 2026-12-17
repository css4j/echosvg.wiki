EchoSVG supports converting a few formats from and to SVG, for example:

- SVG to PNG: [(source)](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-svg/src/main/java/io/sf/carte/echosvg/transcoder/image/PNGTranscoder.java) [(javadoc)](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/PNGTranscoder.html)

- SVG to JPEG: [(source)](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-svg/src/main/java/io/sf/carte/echosvg/transcoder/image/JPEGTranscoder.java) [(javadoc)](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/JPEGTranscoder.html)

- SVG to TIFF: [(source)](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-svg/src/main/java/io/sf/carte/echosvg/transcoder/image/TIFFTranscoder.java) [(javadoc)](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/TIFFTranscoder.html)

- WMF to SVG: [(source)](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-tosvg/src/main/java/io/sf/carte/echosvg/transcoder/wmf/tosvg/WMFTranscoder.java) [(javadoc)](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.tosvg/io/sf/carte/echosvg/transcoder/wmf/tosvg/WMFTranscoder.html)

- [SVG to SVG](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-svg2svg/src/main/java/io/sf/carte/echosvg/transcoder/svg2svg/SVGTranscoder.java), or [pretty-printing SVG](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-svg2svg/src/main/java/io/sf/carte/echosvg/transcoder/svg2svg/PrettyPrinter.java)

<br/>

## Prerequisites

First, you have to declare a dependency on the `echosvg-transcoder` module in your build, for example in Gradle you would put the following in your `build.gradle` file (see [Gradle Notes](https://github.com/css4j/echosvg/wiki/Gradle-Notes) for more information):

```groovy
repositories {
    maven {
        url = "https://css4j.github.io/maven/"
        mavenContent {
            releasesOnly()
        }
        content {
            includeGroupByRegex 'io\\.sf\\..*'
            includeGroup 'io.github.carlosame'
        }
    }
}
```

Then, in your `build.gradle` file you can list the dependencies, for example:
```groovy
dependencies {
    implementation "io.sf.carte:echosvg-transcoder:${echosvgVersion}"
}
```
If you won't use all of the transcoders, just use the sub-module that you need. For example, to convert SVGs to images:
```groovy
dependencies {
    implementation "io.sf.carte:echosvg-transcoder-svg:${echosvgVersion}"
}
```
or the equivalent if you use Maven (please read [Maven Notes](https://github.com/css4j/echosvg/wiki/Maven-Notes) first).

If your project is modular, do not forget

```java
requires io.sf.carte.echosvg.transcoder
```
or, if you use the svg-to-image sub-module as in the previous example:

```java
requires io.sf.carte.echosvg.transcoder.svg
```

<br/>

## API

The base interface for transcoding is [`Transcoder`](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-api/src/main/java/io/sf/carte/echosvg/transcoder/Transcoder.java), and there you will find a single method used to transcode, which takes [input](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-api/src/main/java/io/sf/carte/echosvg/transcoder/TranscoderInput.java) and [output](https://github.com/css4j/echosvg/blob/master/echosvg-transcoder-api/src/main/java/io/sf/carte/echosvg/transcoder/TranscoderOutput.java) objects:

```java
void transcode(TranscoderInput input, TranscoderOutput output) throws TranscoderException;
```
Different transcoders allow you to achieve different things, and in order to configure the transcoding you can set several transcoding hints, which are documented in the API javadocs. Not all of the hints apply to all the transcoders, but common ones that you may use are the following:

### [`KEY_DOCUMENT_ELEMENT`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/XMLAbstractTranscoder.html#KEY_DOCUMENT_ELEMENT), [`KEY_DOCUMENT_ELEMENT_NAMESPACE_URI`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/XMLAbstractTranscoder.html#KEY_DOCUMENT_ELEMENT_NAMESPACE_URI)

You only need to set those hints if you process SVG inside an HTML document, in which case you should do the following:

```java
transcoder.addTranscodingHint(XMLAbstractTranscoder.KEY_DOCUMENT_ELEMENT_NAMESPACE_URI,
     "http://www.w3.org/1999/xhtml");
transcoder.addTranscodingHint(XMLAbstractTranscoder.KEY_DOCUMENT_ELEMENT, "html");
```

Since EchoSVG 2.0 those hints are ignored by the SVG transcoders: if the input document is not SVG, it looks for an embedded SVG image via [`KEY_SVG_SELECTOR`](#KEY_SVG_SELECTOR), or picks the first one if that hint is not set.

### [`KEY_WIDTH`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_WIDTH), [`KEY_HEIGHT`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_HEIGHT)

Expressed in CSS pixels, let you scale the image to a fixed size.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_WIDTH, 600f);
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_HEIGHT, 600f);
```


### [`KEY_DEFAULT_WIDTH`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_DEFAULT_WIDTH), [`KEY_DEFAULT_HEIGHT`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_DEFAULT_HEIGHT)

Sometimes the topmost `<svg>` element omits the `width` and `height` geometry properties, in which case you may want to provide a default. While `KEY_WIDTH` and `KEY_HEIGHT` override the properties of the `svg` element, `KEY_DEFAULT_WIDTH` and `KEY_DEFAULT_HEIGHT` only have an effect when the document does not specify an absolute size.

Also are expressed in CSS pixels. _Requires version 2.6 or higher._

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_DEFAULT_WIDTH, 500f);
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_DEFAULT_HEIGHT, 400f);
```

### [`KEY_MEDIA`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_MEDIA)

Set a valid CSS medium.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_MEDIA, "print");
```

### [`KEY_PREFERS_COLOR_SCHEME`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_PREFERS_COLOR_SCHEME)

The [preferred color scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme), for use in Media Queries.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_PREFERS_COLOR_SCHEME, "dark");
```

_Requires version 2.0 or higher._

### [`KEY_RESOLUTION_DPI`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_RESOLUTION_DPI)

The resolution expressed in `dpi`. If not set, the resolution will be computed from `KEY_PIXEL_UNIT_TO_MILLIMETER` if present.

Default is `96`.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_RESOLUTION_DPI, 72f);
```

_Requires version 2.0 or higher._

### [`KEY_EXECUTE_ONLOAD`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_EXECUTE_ONLOAD)

Execute the script's `onload` event (Javascript is supported via [Rhino](https://github.com/mozilla/rhino) but should not be used on untrusted scripts, please read [SECURITY.md](https://github.com/css4j/echosvg/blob/master/SECURITY.md)).

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_EXECUTE_ONLOAD, Boolean.TRUE);
```

### [`KEY_SVG_SELECTOR`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_SVG_SELECTOR)

If the SVG image is embedded inside an HTML document which contains several embedded SVGs, you can set a selector that points to the desired one.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_SVG_SELECTOR, ".svgclass");
```

### [`KEY_DEFAULT_FONT_FAMILY`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_DEFAULT_FONT_FAMILY)

As the name implies, allows setting the default font family.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_DEFAULT_FONT_FAMILY, "Helvetica");
```

### [`KEY_USER_STYLESHEET_URI`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.api/io/sf/carte/echosvg/transcoder/SVGAbstractTranscoder.html#KEY_USER_STYLESHEET_URI)

A URI to a [user stylesheet](https://www.w3.org/TR/css-cascade-4/#cascade-origin-user) that can be employed to customize the styles.

```java
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_USER_STYLESHEET_URI, "file:///path/to/user.css");
```

### [`KEY_BACKGROUND_COLOR`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/ImageTranscoder.html#KEY_BACKGROUND_COLOR)

For image transcoders only, allows setting a background color.

```java
transcoder.addTranscodingHint(ImageTranscoder.KEY_BACKGROUND_COLOR, Color.cyan);
```

### [`KEY_QUALITY`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/JPEGTranscoder.html#KEY_QUALITY)

For the JPEG transcoder only, sets the desired quality (0 to 1).

```java
transcoder.addTranscodingHint(JPEGTranscoder.KEY_QUALITY, 0.86f);
```

### [`KEY_COMPRESSION_LEVEL`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/PNGTranscoder.html#KEY_COMPRESSION_LEVEL)

Sets the compression level used in the PNG encoding (the default native encoder uses `9` by default, which is excessive for some use cases).

```java
transcoder.addTranscodingHint(PNGTranscoder.KEY_COMPRESSION_LEVEL, 4);
```

### [`KEY_KEYWORD_TEXT`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/PNGTranscoder.html#KEY_KEYWORD_TEXT)

Embed textual information (like copyright, author, description, etc) in rendered PNG images.

```java
String[] text = { "Copyright", "Copyright © 2024 ACME Inc.",
    "Description", "Bar chart",
    "Software", "EchoSVG" };

transcoder.addTranscodingHint(PNGTranscoder.KEY_KEYWORD_TEXT, text);
```

### [`KEY_COMPRESSED_TEXT`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/PNGTranscoder.html#KEY_COMPRESSED_TEXT)

Embed compressed textual information (like copyright, author, description, etc) in rendered PNG images.

```java
String[] text = { "Copyright", "Copyright © 2024 ACME Inc.",
    "Description", "Bar chart",
    "Software", "EchoSVG" };

transcoder.addTranscodingHint(PNGTranscoder.KEY_COMPRESSED_TEXT, text);
```
This one is like `KEY_KEYWORD_TEXT` but compressed.

### [`KEY_INTERNATIONAL_TEXT`](https://carte.sourceforge.io/api/echosvg/io.sf.carte.echosvg.transcoder.svg/io/sf/carte/echosvg/transcoder/image/PNGTranscoder.html#KEY_INTERNATIONAL_TEXT)

Embed internationalized textual information in rendered PNG images.

```java
String[] iText = { "Description", "en", "Description", "My image.",
    "Description", "es", "Descripción", "Mi imagen." };

transcoder.addTranscodingHint(PNGTranscoder.KEY_INTERNATIONAL_TEXT, iText);
```

<br/>

## Examples

### Transcode an SVG file into PNG

```java
// Instantiate and configure the transcoder
PNGTranscoder transcoder = new PNGTranscoder();
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_DEFAULT_FONT_FAMILY, "Open Sans");

// It is recommended to set the URI
String uri = originFile.toURI().toString();
TranscoderInput input = new TranscoderInput(uri);

// Read the file and transcode
try (FileReader reader = new FileReader(originFile, StandardCharsets.UTF_8);
        FileOutputStream ostream = new FileOutputStream(destinationFile)) {
    input.setReader(reader);
    TranscoderOutput output = new TranscoderOutput(ostream);
    transcoder.transcode(input, output);
}
```

### Transcode from the JDK DOM

Sometimes we want to transcode a document that we got from a different DOM implementation. In this example we first load the document into the JDK's DOM, then transcode it.

```java
// Instantiate and configure the transcoder
PNGTranscoder transcoder = new PNGTranscoder();
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_DEFAULT_FONT_FAMILY, "Open Sans");

// The DocumentBuilder
DocumentBuilderFactory dbFactory = DocumentBuilderFactory.newInstance();
dbFactory.setNamespaceAware(true);
DocumentBuilder builder = dbFactory.newDocumentBuilder();
Document document;

// Parse into DOM
try (FileReader reader = new FileReader(originFile, StandardCharsets.UTF_8)) {
    document = builder.parse(reader);
}

// It is recommended to set the URI
document.setDocumentURI(originFile.toURI().toString());

// The document is the input
TranscoderInput input = new TranscoderInput(document);

try (FileOutputStream ostream = new FileOutputStream(destinationFile)) {
    TranscoderOutput output = new TranscoderOutput(ostream);
    transcoder.transcode(input, output);
}
```

### Transcode SVG located inside an HTML file

Now we have an HTML document which contains a single SVG file that we want to transcode (set `KEY_SVG_SELECTOR` if the document contains multiple embedded SVG images). To parse the HTML you can use the [validator.nu parser](https://github.com/validator/htmlparser), which is one of the parsers used by Mozilla Firefox.

First make sure to put a recent version of the parser in the class/module path. In Gradle:
```groovy
implementation group: 'io.github.carlosame', name: 'htmlparser', version: '1.5.1'
```
or in Maven:
```xml
<dependency>
    <groupId>io.github.carlosame</groupId>
    <artifactId>htmlparser</artifactId>
    <version>1.5.1</version>
</dependency>
```
Then the Java code would be like the following
```java
// Instantiate and configure the transcoder
PNGTranscoder transcoder = new PNGTranscoder();
transcoder.addTranscodingHint(XMLAbstractTranscoder.KEY_DOCUMENT_ELEMENT_NAMESPACE_URI,
     "http://www.w3.org/1999/xhtml");
transcoder.addTranscodingHint(XMLAbstractTranscoder.KEY_DOCUMENT_ELEMENT, "html");
transcoder.addTranscodingHint(SVGAbstractTranscoder.KEY_DEFAULT_FONT_FAMILY, "Open Sans");

// It is recommended to set the URI
String uri = originFile.toURI().toString();
TranscoderInput input = new TranscoderInput(uri);

// Instantiate and configure the parser
HtmlParser parser = new HtmlParser(XmlViolationPolicy.ALTER_INFOSET);
parser.setCommentPolicy(XmlViolationPolicy.ALLOW);
parser.setXmlnsPolicy(XmlViolationPolicy.ALLOW);

input.setXMLReader(parser);

// Read the file and transcode
try (FileReader reader = new FileReader(originFile, StandardCharsets.UTF_8);
        FileOutputStream ostream = new FileOutputStream(destinationFile)) {
    input.setReader(reader);
    TranscoderOutput output = new TranscoderOutput(ostream);
    transcoder.transcode(input, output);
}
```
<br/>

## Foreign elements with `CSSTranscodingHelper`

If your images include foreign elements, give the [`CSSTranscodingHelper`](https://github.com/css4j/echosvg/wiki/CSSTranscodingHelper) a try. It is basically a wrapper over the transcoder, with a CSS layout engine and limited support for foreign elements.