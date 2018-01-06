    Highlight v3.41

# Language Definitions References

Useful references for creating your own Highlight syntax definition files.


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [Introduction](#introduction)
- [Syntax Elements](#syntax-elements)
    - [Keywords](#keywords)
    - [Comments](#comments)
    - [Strings](#strings)
    - [PreProcessor](#preprocessor)
    - [NestedSections](#nestedsections)
    - [Description](#description)
    - [Digits](#digits)
    - [Identifiers](#identifiers)
    - [Operators](#operators)
    - [EnableIndentation](#enableindentation)
    - [IgnoreCase](#ignorecase)
- [External Links](#external-links)

<!-- /MarkdownTOC -->

-----

# Introduction

Language definitions are Lua files with "`.lang`" extension, stored in Highlight's "`langDef`" subfolder.

Language definitions are documented in Highlight's [`README`][README] file, under section "__[3.2 LANGUAGE DEFINITIONS][README 3.2]__". The [`README_PLUGINS`][README_PLUGINS] file contains useful information too.


# Syntax Elements

The full list of supported syntax elements, one by one, with their [official documentation description][README 3.2] followed by comments and examples.

## Keywords

```
Keywords = { Id, List|Regex, Group? }

  Id:    Integer, keyword group id (values 1-4, can be reused for several keyword
         groups)
  List:  List, list of keywords
  Regex: String, regular expression
  Group: Integer, capturing group id of regular expression, defines part of regex
         which should be returned as keyword (optional; if not set, the match
         with the highest group number is returned (counts from left to right))
```

## Comments

```
Comments = { {Block, Nested?, Delimiter={Open, Close?} }

  Block:     Boolean, true if comment is a block comment
  Nested:    Boolean, true if block comments can be nested (optional)
  Delimiter: List, contains open delimiter regex (line comment) or open and close
             delimiter regexes (block comment)
```

## Strings

```
Strings = { Delimiter|DelimiterPairs={Open, Close, Raw?}, Escape?, Interpolation?,
            RawPrefix?, AssertEqualLength? }

  Delimiter:         String, regular expression which describes string delimiters
  DelimiterPairs:    List, includes open and close delimiter expressions if not
                     equal, includes optional Raw flag as boolean which marks
                     delimiter pair to contain a raw string
  Escape:            String, regex of escape sequences (optional)
  Interpolation:     String, regex of interpolation sequences (optional)
  RawPrefix:         String, defines raw string indicator (optional)
  AssertEqualLength: Boolean, set true if delimiters must have the same length
```

## PreProcessor

```
PreProcessor = { Prefix, Continuation? }

  Prefix:        String, regular expression which describes open delimiter
  Continuation:  String, contains line continuation character (optional).
```

## NestedSections

```
NestedSections = {Lang, Delimiter= {} }

  Lang:      String, name of nested language
  Delimiter: List, contains open and close delimiters of the code section
```

## Description

```
Description:       String, Defines syntax description
```

## Digits

```
Digits:            String, Regular expression which defines digits (optional)
```

## Identifiers

```
Identifiers:       String, Regular expression which defines identifiers
                   (optional)
```

## Operators

```
Operators:         String, Regular expression which defines operators
```

## EnableIndentation

```
EnableIndentation: Boolean, set true if syntax may be reformatted and indented
```

## IgnoreCase

```
IgnoreCase:        Boolean, set true if keyword case should be ignored
```


# External Links

- [`README`][README] (HL v3.41):
    - "[3.2 LANGUAGE DEFINITIONS][README 3.2]"
        - [List of HL internal states variables][README HL States]
- [`README_PLUGINS`][README_PLUGINS] (HL v3.41):
    - "[3. SYNTAX CHUNK ELEMENTS][README_PLUGINS 3]"
        - [List of HL internal states variables][README_PLUGINS HL States]







[README]: https://github.com/andre-simon/highlight/blob/3.41/README "Highlight v3.41 README"

[README 3.2]: https://github.com/andre-simon/highlight/blob/3.41/README#L488 "Highlight v3.41 README » Section 3.2 LANGUAGE DEFINITIONS"

[README HL States]: https://github.com/andre-simon/highlight/blob/3.41/README#L569 "Highlight v3.41 README » List of internal highlighting states variables"


[README_PLUGINS]: https://github.com/andre-simon/highlight/blob/3.41/README_PLUGINS "Highlight v3.41 README_PLUGINS"

[README_PLUGINS 3]: https://github.com/andre-simon/highlight/blob/3.41/README_PLUGINS#L70 "Highlight v3.41 README_PLUGINS » 3. SYNTAX CHUNK ELEMENTS"

[README_PLUGINS HL States]: https://github.com/andre-simon/highlight/blob/3.41/README_PLUGINS#L95 "Highlight v3.41 README_PLUGINS » List of internal highlighting states variables"