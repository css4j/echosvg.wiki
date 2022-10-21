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

### Security

The codebase needs a security hardening, as explained in [#41](https://github.com/css4j/echosvg/issues/41). Only very recently Batik started to fix the security model issues mentioned by #41, although their current fix is incomplete and will break some scripts.

<br/>

### Broken test suite

Batik's test suite has reproducibility and usability issues, see [From Batik test suite to EchoSVG tests](https://github.com/css4j/echosvg/wiki/From-Batik-test-suite-to-EchoSVG-tests).

<br/>

## The fork

Once it became clear that Batik was in a semi-zombie state and it could take forever to fix the issues, the EchoSVG fork was made. It was created to serve the needs of a specific project, but has proven useful to other people too.

If you still have questions about the fork or why to use EchoSVG instead of Batik, please check for an existing [discussion](https://github.com/css4j/echosvg/discussions) about it, or open a new one.