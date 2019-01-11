    Highlight v3.48

Highlight v3.45 introduced a new feature (experimental) that allows to test if a source file is being syntax highlighted as expected.


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [The New Syntax Tests Feature](#the-new-syntax-tests-feature)
- [Highlight Testcases Manual](#highlight-testcases-manual)
- [Syntax Tests Examples](#syntax-tests-examples)

<!-- /MarkdownTOC -->

-----

# The New Syntax Tests Feature

Highlight will automatically carry out syntax tests when the input filename starts with `syntax_test_`.

The test system was inspired by [Sublime Text's syntax tests] and it's very simple to use. It exploits columns markers and state indicators in comment lines within the source file to indicate the expected highlight state for elements in the previous non-comment line of code:

```cpp
#include "myheader"
//< ppc  ^^^^^^^^^^ pps
```

In the above example, the notation in the comment line informs Highlight to check that that the tokens in the previous line are highlighted correctly:

- `#include` as _preprocessor string_ (pps)
- `"myheader"` as _preprocessor string_ (pps).

Highlight will report test failures via console messages.

# Highlight Testcases Manual

For more details, refer to the _Highlight Testcases Manual_ that ships with Highlight:

- [`README_TESTCASES.adoc`][README_TESTCASES]

# Syntax Tests Examples

For some syntax tests examples, have a look at the new project dedicated to Highlight language tests (WIP):

- https://gitlab.com/tajmone/highlight-test-suite

The ultimate goal of the project is to gather under the same roof syntax tests for all the languages that ship with Highlight. Syntax developers can fork the project and use branches to test their changes to current langDefs or their new language definitions, before submitting them to the Highlight project. A test suite provides a solid starting point to ensure that changes to a syntax definition don't have unexpected side effects.

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

[README_TESTCASES]: https://gitlab.com/saalen/highlight/blob/master/README_TESTCASES.adoc "View Highlight Testcases Manual"

[Sublime Text's syntax tests]: https://www.sublimetext.com/docs/3/syntax.html#testing "See Sublime Text 3 documentation on syntax tests"

<!-- EOF -->