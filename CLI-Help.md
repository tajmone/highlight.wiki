    Highlight v3.54

<!--/////////////////////////////////////////////
    /// THIS IS AN AUTO-GENERATED DOCUMENT!!! ///
    /////////////////////////////////////////////
    Any manual changes to this document will be
    overwritten by automated scripted updates!
    =============================================-->

For a quick-reference, this page reproduces all the Help texts available via Highlight command line tool.

-----

**Table of Contents**

- [Command Line Help](#command-line-help)
- [Topic-Specific Help](#topic-specific-help)
    - [Syntax Help](#syntax-help)
    - [Themes Help](#themes-help)
    - [Plugins Help](#plugins-help)
    - [Config Help](#config-help)
    - [Tests Help](#tests-help)
- [Highlight Version Info](#highlight-version-info)

-----

# Command Line Help

Here’s the text output of the `highlight --help` command:

```
USAGE: highlight [OPTIONS]... [FILES]...

General options:

 -B, --batch-recursive=<wc>     convert all matching files, searches subdirs
                                  (Example: -B '*.cpp')
 -D, --data-dir=<directory>     set path to data directory
     --config-file=<file>       set path to a lang or theme file
 -d, --outdir=<directory>       name of output directory
 -h, --help[=topic]             print this help or a topic description
                                  <topic> = [syntax, theme, plugin, config, test]
 -i, --input=<file>             name of single input file
 -o, --output=<file>            name of single output file
 -P, --progress                 print progress bar in batch mode
 -q, --quiet                    suppress progress info in batch mode
 -S, --syntax=<type>            specify type of source code
     --syntax-by-name=<name>    specify type of source code by given name
                                  will not read a file of this name, useful for stdin
 -v, --verbose                  print debug info
     --force[=syntax]           generate output if input syntax is unknown
     --list-scripts=<type>      list installed scripts
                                  <type> = [langs, themes, plugins]
     --list-cat=<categories>    filter the scripts by the given categories
                                  (example: --list-cat='source;script')
     --max-size=<size>          set maximum input file size
                                  (examples: 512M, 1G; default: 256M)
     --plug-in=<script>         execute Lua plug-in script; repeat option to
                                  execute multiple plug-ins
     --plug-in-param=<value>    set plug-in input parameter
     --print-config             print path configuration
     --print-style              print stylesheet only (see --style-outfile)
     --skip=<list>              ignore listed unknown file types
                                  (Example: --skip='bak;c~;h~')
     --start-nested=<lang>      define nested language which starts input
                                  without opening delimiter
     --stdout                   output to stdout (batch mode, --print-style)
     --validate-input           test if input is text, remove Unicode BOM
     --version                  print version and copyright information


Output formatting options:

 -O, --out-format=<format>      output file in given format
                                  <format>=[html, xhtml, latex, tex, odt, rtf,
                                  ansi, xterm256, truecolor, bbcode, pango, svg]
 -c, --style-outfile=<file>     name of style file or print to stdout, if
                                  'stdout' is given as file argument
 -e, --style-infile=<file>      to be included in style-outfile (deprecated)
                                  use a plug-in file instead
 -f, --fragment                 omit document header and footer
 -F, --reformat=<style>         reformats and indents output in given style
                                  <style> = [allman, gnu, google, horstmann,
                                  java, kr, linux, lisp, mozilla, otbs, pico,
                                  vtk, ratliff, stroustrup, webkit, whitesmith, user]
                                  The user style does not apply a predefined scheme.
                                  Use --reformat-option to define the reformatting.
     --reformat-option=<opt>    apply an astyle cmd line option (assumes -F)
 -I, --include-style            include style definition in output file
 -J, --line-length=<num>        line length before wrapping (see -V, -W)
 -j, --line-number-length=<num> line number width incl. left padding (default: 5)
     --line-range=<start-end>   output only lines from number <start> to <end>
 -k, --font=<font>              set font (specific to output format)
 -K, --font-size=<num?>         set font size (specific to output format)
 -l, --line-numbers             print line numbers in output file
 -m, --line-number-start=<cnt>  start line numbering with cnt (assumes -l)
 -s, --style=<style>            set colour style (theme). See  --base16
 -t, --replace-tabs=<num>       replace tabs by <num> spaces
 -T, --doc-title=<title>        document title
 -u, --encoding=<enc>           set output encoding which matches input file
                                  encoding; omit encoding info if set to NONE
 -V, --wrap-simple              wrap lines after 80 (default) characters w/o
                                  indenting function parameters and statements
 -W, --wrap                     wrap lines after 80 (default) characters
     --wrap-no-numbers          omit line numbers of wrapped lines
                                  (assumes -l)
 -z, --zeroes                   pad line numbers with 0's
     --base16[=theme]           use a theme of the Base16 collection
     --delim-cr                 set CR as end-of-line delimiter (MacOS 9)
     --isolate                  output each syntax token separately (verbose output)
     --keep-injections          output plug-in injections in spite of -f
     --kw-case=<case>           change case of case insensitive keywords
                                  <case> =  [upper, lower, capitalize]
     --no-trailing-nl           omit trailing newline
     --no-version-info          omit version info comment


(X)HTML output options:

 -a, --anchors                  attach anchor to line numbers
 -y, --anchor-prefix=<str>      set anchor name prefix
 -N, --anchor-filename          use input file name as anchor prefix
 -C, --print-index              print index with hyperlinks to output files
 -n, --ordered-list             print lines as ordered list items
     --class-name=<name>        set CSS class name prefix;
                                  omit class name if set to NONE
     --inline-css               output CSS within each tag (verbose output)
     --enclose-pre              enclose fragmented output with pre tag 
                                  (assumes -f)


LaTeX output options:

 -b, --babel                    disable Babel package shorthands
 -r, --replace-quotes           replace double quotes by \dq{}
     --beamer                   adapt output for the Beamer package
     --pretty-symbols           improve appearance of brackets and other symbols


RTF output options:

     --page-color               include page color attributes
 -x, --page-size=<ps>           set page size 
                                  <ps> = [a3, a4, a5, b4, b5, b6, letter]
     --char-styles              include character stylesheets


SVG output options:

     --height                   set image height (units allowed)
     --width                    set image width (see --height)


Terminal escape output options (xterm256 or truecolor):

     --canvas[=width]           set background colour padding (default: 80)


GNU source-highlight compatibility options:

     --doc                      create stand alone document
     --no-doc                   cancel the --doc option
     --css=filename             the external style sheet filename
     --src-lang=STRING          source language
 -t, --tab=INT                  specify tab length
 -n, --line-number[=0]          number all output lines, optional padding
     --line-number-ref[=p]      number all output lines and generate an anchor,
                                  made of the specified prefix p + the line
                                  number  (default='line')
     --output-dir=path          output directory
     --failsafe                 if no language definition is found for the
                                  input, it is simply copied to the output


If no in- or output files are specified, stdin and stdout will be used.
Since version 3.44, reading from stdin can also be triggered by the '-' option.
Default output format: xterm256 or truecolor if appropriate, HTML otherwise.
Style definitions are stored in highlight.css (HTML, XHTML, SVG) or
highlight.sty (LaTeX, TeX) if neither -c nor -I is given.
Reformatting code (-F) will only work with C, C++, C# and Java input files.
Wrapping lines with -V or -W will cause faulty highlighting of long single
line comments and directives. Using line-range might interfere with multi
line syntax elements. Use with caution.

Run highlight --list-scripts=langs to see all supported syntax types.

Refer to README files how to apply plug-ins to customize the output.

Updates and information: http://www.andre-simon.de/
```
# Topic-Specific Help

Highlight v3.49 introduced topic-specific help via the `--help=<topic>` option, where `<topic>` can be one of following: `syntax`, `theme`, `plugin`, `config` or `test`.

## Syntax Help

Here’s the text output of the `highlight --help=syntax` command:

```
SYNTAX HELP:

A language definition describes syntax elements of a programming language which
will be highlighted by different colours and font types.

These definitions are saved as Lua scripts in HL_DATA_DIR/langDefs.
File extensions and shebangs are mapped to language definitions in 
filetypes.conf (see --print-config for the configuration search paths).

Apply custom language definitions with --config-file.

Use plug-in scripts (--plug-in) to modify syntax parsing and output.

Print all installed language definitions with --list-scripts=langs.

Exemplary config files:
c.lang:      C and C++ syntax file (compiled sources) 
python.lang: Python syntax file    (script sources)
ini.lang:    INI syntax file       (configuration)
xml.lang:    XML syntax file       (markup)

Refer to README files for configuration syntax and examples.
```

## Themes Help

Here’s the text output of the `highlight --help=theme` command:

```
THEME HELP:

A colour theme defines the formatting of recognized syntax elements.

These descriptions are saved as Lua scripts in HL_DATA_DIR/themes.

Apply custom themes with --config-file.

Use plug-in scripts (--plug-in) to modify the formatting output.

Print all installed themes with --list-scripts=themes.

Use --base16 to read a theme of the Base16 set.

Exemplary config files:
darkspectrum.theme: dark canvas (vim) 
edit-eclipse:       light canvas (IDE)
bespin.lang:        dark canvas  (Base16)

Refer to README files for configuration syntax and examples.
```

## Plugins Help

Here’s the text output of the `highlight --help=plugin` command:

```
PLUG-IN HELP:

The plug-in interface allows modifications of syntax parsing, colouring and
the document's header and footer.

The --plug-in option reads the path of a Lua script which overrides or
enhances the settings of theme and language definition files. Plug-ins make
it possible to apply custom settings without the need to edit installed
configuration files.
You can apply multiple plugins by using the --plug-in option more than once.

Pass arguments to a plug-in with --plug-in-param.

Print all installed themes with --list-scripts=plugins.

Exemplary config files:
cpp_qt.lua:             Add Qt keywords to C and C++ (simple structure)
outhtml_codefold.lua:   Adds code folding for C style languages, and more (advanced)
bash_ref_man7_org.lua:  Add man7.org reference links to Bash output (advanced)

See README_PLUGINS.adoc for a detailed description and examples of packaged plugins.
```

## Config Help

Here’s the text output of the `highlight --help=config` command:

```
CONFIG HELP:

Highlight is configured by a set of Lua scripts and environment variables.
See --print-config for the configuration file search paths.

List of environment variables:
HIGHLIGHT_DATADIR: sets the path to highlight's configuration scripts
HIGHLIGHT_OPTIONS: may contain command line options, but no input file paths

Highlight reads TERM and COLORTERM to determine the appropriate default output.
```

## Tests Help

Here’s the text output of the `highlight --help=test` command:

```
SYNTAX TEST HELP:

The syntax parsing can be validated with test state indicators embedded in comments.
These are recognized in files saved as syntax_test_*.

A test case is defined by two entities: column and expected state.
The column is defined by ^ (here) or < (comment start / first column).
This indicator points at the tested syntax element of the previous line.
The state identifiers match the corresponding HTML output CSS class names.

See README_TESTCASES.adoc for a detailed description and examples.
```

# Highlight Version Info

And here’s the text output of the `highlight --version` command:

```

 highlight version 3.54
 Copyright (C) 2002-2019 Andre Simon <a dot simon at mailbox.org>

 Argparser class
 Copyright (C) 2006-2008 Antonio Diaz Diaz <ant_diaz at teleline.es>

 Artistic Style Classes (3.1)
 Copyright (C) 2006-2018 by Jim Pattee <jimp03 at email.com>
 Copyright (C) 1998-2002 by Tal Davidson

 Diluculum Lua wrapper (1.0)
 Copyright (C) 2005-2013 by Leandro Motta Barros

 xterm 256 color matching functions
 Copyright (C) 2006 Wolfgang Frisch <wf at frexx.de>

 This software is released under the terms of the GNU General Public License.
 For more information about these matters, see the file named COPYING.

```

--------------

> **NOTE** — This page is autogenerated via a [script].
> Any manual edits to the page will be lost when the page is updated.

--------------

[script]: https://gitlab.com/saalen/highlight/wikis/highlight-help2md.sh "View script source"

