Help us build a beautiful Highlight documentation!


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [Why Contribute?](#why-contribute)
- [Who Can Contribute?](#who-can-contribute)
- [Editing The Wiki](#editing-the-wiki)
- [A Few Editing Guidelines](#a-few-editing-guidelines)
    - [It's Open Source](#its-open-source)
    - [Keep It Markdown](#keep-it-markdown)
    - [Mind the TOC](#mind-the-toc)

<!-- /MarkdownTOC -->

-----

# Why Contribute?

Highlight is an open source tool enjoyed by a huge number of users, and steadily growing through the efforts of contributors from the open source community.

Documentation plays an important role in the final experience of any tool. 

# Who Can Contribute?

If you're an experience Highlight user, consider helping the project by submitting new contents to this Wiki. If you're native language is other than English, consider forking the [upstream Highlight repository] and starting your own Highlight Wiki in your mother tongue.

# Editing The Wiki

This Wiki is public and open to contributions: you can [edit pages and create new ones directly from your browser], or you can [clone the Wiki to your local machine] and edit it just like any other Git repository.

# A Few Editing Guidelines

## It's Open Source

<mark>By contributing contents to this Wiki __you understand and implicitly accept__ that others might reuse these contents in other projects without restrictions.</mark>

## Keep It Markdown

GitHub projects' Wiki can host pages in a variety of markup syntaxes. For the sake of consistency an easier maintainance, I would like all pages in this Wiki to be in GitHub flavoured markdown (aka "GFM"), which is a very popular markdown variant as well as GitHub's native markup syntax.

If you're more confortable writing in other markup syntaxes, you could use pandoc to convert from your favourite markup syntax to GFM:

- http://pandoc.org/

## Mind the TOC

You might have notice that most pages in this Wiki have a Table of Contents. When looking at a page's source, you might notice that the TOC is enclosed in HTML comments:

```markdown
**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [Introduction](#introduction)

<!-- /MarkdownTOC -->

```

These HTML comment tags are used by a [Sublime Text 3] plugin, called [MarkdownTOC], to automagically generated a GitHub compliant Table of Content when saving the document.

So, please don't touch the TOC's comments tags. If you don't have Sublime Text, don't worry aobut the TOC contents: when I'll see that a page was changed I'll take car of updating its TOC. Any manual changes to the TOC will be overwritten and lost every time [MarkdownTOC] regenerates a new TOC from scratch.


All contributions are welcome and apreciated.

Tristano Ajmone



[upstream Highlight repository]: https://github.com/andre-simon/highlight "Visit Highlight's upstream repo"



[edit pages and create new ones directly from your browser]: https://help.github.com/articles/adding-wiki-pages-via-the-online-interface/ "See GitHub Help article on how edit Wiki pages from your browser"

[clone the Wiki to your local machine]: https://help.github.com/articles/adding-and-editing-wiki-pages-locally/ "See GitHub Help article on how to clone Wikis locally"


[Sublime Text 3]: https://www.sublimetext.com/ "Visit Sublime Text website"

[MarkdownTOC]: https://packagecontrol.io/packages/MarkdownTOC "View MarkdownTOC page at PackageControl.io"