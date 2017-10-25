        Highlight v3.39 | pandoc v1.19.2.1 | PP v2.0

Integrating Highlight in Pandoc Workflow
========================================

This page provides useful information on how to integrate Highlight into Markdown and reStructuredText source documents processed by pandoc.

------------------------------------------------------------------------

**Table of Contents**

<!-- #toc -->
-   [Introduction](#introduction)
    -   [Pandoc](#pandoc)
    -   [PP](#pp)
    -   [Highlight Macros](#highlight-macros)
-   [Further Reading and Live Examples](#further-reading-and-live-examples)

<!-- /toc -->

------------------------------------------------------------------------

Introduction
============

The solution proposed here relies on three tools to achieve integration of Highlight in pandoc source files:

1.  Pandoc
2.  PP (a generic pandoc preprocessor)
3.  The `Highlight.pp` macros files found in Highlight’s [`/examples/padoc/`](https://github.com/andre-simon/highlight/tree/master/examples/pandoc) folder

Pandoc
------

-   <http://pandoc.org>

Pandoc — aka “the universal markup converter” — is a well known command line tool for converting documents from one format to another, and especially from/to various markdown flavors, including “pandoc markdown” (an extended markdown variant introduced by pandoc itself).

Pandoc is widely used for academic papers and technical documentation, so it comes with a built-in syntax highlighter. As of v1.19, pandoc doesn’t currently support third party syntax highlighters, and the supported languages are hardcoded into pandoc and not extensible by the end user without recompiling pandoc (even though [this will soon change](https://github.com/jgm/pandoc/issues/3334)).

Furthermore, pandoc doesn’t provide any means to import the source code from an external file — every time the source file changes, you have to manually copy-&-paste its contents again.

PP
--

-   <http://cdsoft.fr/pp/>

*Highlight PP-Macros* leverages PP, a generic preprocessor “written with pandoc in mind”. PP adds to the pandoc workflow the power of user definable macros and a set of built-in macros for cross-platform file I/O operations and conditional branching — and many other great features not cover here.

Since one of PP’s goals was to introduce literate programming functionality to the pandoc workflow, it provides a solid base for handling external files, invoking third party tools, and perform operations on blocks of source code.

Highlight Macros
----------------

-   [`/examples/pandoc/Highlight.pp`](https://github.com/andre-simon/highlight/blob/master/examples/pandoc/Highlight.pp)

The file “`Highlight.pp`” from the examples folder contains the macros for integrating Highlight in pandoc workflow. It was taken from the “**Pandoc Goodies**” project, this file being one of the various macros modules that make up the *PP-Macros Library* subproject hosted therein:

-   <https://github.com/tajmone/pandoc-goodies/tree/master/pp>

If you intend using Highlight pp-macros, you are strongly adviced to check regularly the above link for updated versions of “`Highlight.pp`”:

-   [`/pp/macros/Highlight.pp`](https://github.com/tajmone/pandoc-goodies/blob/master/pp/macros/Highlight.pp) — at “Pandoc Goodies” project

The macros in the `/examples/pandoc/` folder are intended mainly as a starting example of how to integrate Highlight into pandoc workflow, and they may not reflect the latest release of the macros found on the Pandoc Goodies project.

Further Reading and Live Examples
=================================

-   Highlight `/examples/pandoc/`:
    -   [Using Highlight With Pandoc](http://htmlpreview.github.io/?https://github.com/andre-simon/highlight/blob/master/examples/pandoc/README.html) — Live HTML preview
    -   [`example.html`](http://htmlpreview.github.io/?https://github.com/andre-simon/highlight/blob/master/examples/pandoc/example.html) — Live HTML preview
-   “**Pandoc Goodies**” project:
    -   [PP Macros Introduction](https://github.com/tajmone/pandoc-goodies/blob/master/pp/README.md)
    -   [Highlight PP-Macros Test](http://htmlpreview.github.io/?https://github.com/tajmone/pandoc-goodies/blob/master/pp/test/Highlight.html) — Live HTML preview

