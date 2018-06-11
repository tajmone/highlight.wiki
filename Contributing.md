Help us build a beautiful Highlight documentation!

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Why Contribute?](#why-contribute)
- [Who Can Contribute?](#who-can-contribute)
- [Editing The Wiki](#editing-the-wiki)
- [A Few Guidelines](#a-few-guidelines)
    - [It's Free as In WTFPL](#its-free-as-in-wtfpl)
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

# A Few Guidelines

## It's Free as In WTFPL

By contributing contents to this Wiki __you understand and implicitly accept__ that others might reuse these contents in other projects without restrictions.

I've willingly avoided to attach any license and strings to these contents because of the intricacy of licenses relating to documentation. I'd rather openly state that people you should free to reuses these contents as they deem fit. The purpose of the Wiki is to spread knowledge on Highlight and its usage, and whoever is doing so is helping this project too. 

Being a project open to users' contributions, where pages are intended to be edited over again by different people, there is not point in claiming any authorship either, except when quoting others.

The philosophy behind this Wiki is very well summarized at this link:

- http://www.wtfpl.net/

you should visit the above link before contributing to the Wiki.

If you are not at ease with the idea that your contributed contents will not carry your authorship, or that they might be reused and edited by others, without them asking your permission and/or crediting you for them, then this Wiki might not be the right thing for you, and you should consider starting a documentation project of your own, using a license that safeguards your work as you see it fit.

## Keep It Markdown

GitHub projects' Wiki can host pages in a variety of markup syntaxes. For the sake of consistency an easier maintainance, I would like all pages in this Wiki to be in GitHub flavoured markdown (aka "GFM"), which is a very popular markdown variant as well as GitHub's native markup syntax.

If you're more confortable writing in other markup syntaxes, you could use pandoc to convert from your favourite markup syntax to GFM:

- http://pandoc.org/

## Mind the TOC

You might have notice that most pages in this Wiki have a Table of Contents. When looking at a page's source, you might notice that the TOC is enclosed in HTML comments:

```markdown
**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)

<!-- /MarkdownTOC -->

```

These HTML comment tags are used by a [Sublime Text 3] plugin, called [MarkdownTOC], to automagically generated a GitHub compliant Table of Content when saving the document.

So, please don't touch the TOC's comments tags. If you don't have Sublime Text, don't worry aobut the TOC contents: when I'll see that a page was changed I'll take car of updating its TOC. Any manual changes to the TOC will be overwritten and lost every time [MarkdownTOC] regenerates a new TOC from scratch.


All contributions are welcome and apreciated.

Tristano Ajmone

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

[Highlight]: http://www.andre-simon.de/doku/highlight/en/highlight.php "Visit Highlight’s homepage at www.andre-simon.de"
[HL GitLab]: https://gitlab.com/saalen/highlight "Visit Highlight’s source repository on GitLab"

[upstream Highlight repository]: https://gitlab.com/saalen/highlight "Visit Highlight’s source repository on GitLab"



[edit pages and create new ones directly from your browser]: https://help.github.com/articles/adding-wiki-pages-via-the-online-interface/ "See GitHub Help article on how edit Wiki pages from your browser"

[clone the Wiki to your local machine]: https://help.github.com/articles/adding-and-editing-wiki-pages-locally/ "See GitHub Help article on how to clone Wikis locally"


[Sublime Text 3]: https://www.sublimetext.com/ "Visit Sublime Text website"

[MarkdownTOC]: https://packagecontrol.io/packages/MarkdownTOC "View MarkdownTOC page at PackageControl.io"