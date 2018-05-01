<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Trac Macros
===========

<div class="wiki-toc">

1.  [Trac Macros](WikiMacros.html#TracMacros)
    1.  [Using Macros](WikiMacros.html#UsingMacros)
        1.  [Getting Detailed Help](WikiMacros.html#GettingDetailedHelp)
        2.  [Example](WikiMacros.html#Example)
    2.  [Available Macros](WikiMacros.html#AvailableMacros)
    3.  [Macros from around the
        world](WikiMacros.html#Macrosfromaroundtheworld)
    4.  [Developing Custom
        Macros](WikiMacros.html#DevelopingCustomMacros)
        1.  [Macro without
            arguments](WikiMacros.html#Macrowithoutarguments)
        2.  [Macro with arguments](WikiMacros.html#Macrowitharguments)

</div>

Trac macros are plugins to extend the Trac engine with custom
'functions' written in Python. A macro inserts dynamic HTML data in any
context supporting
<a href="WikiFormatting.html" class="wiki">WikiFormatting</a>. Its
syntax is `[[macro-name(optional-arguments)]]`.

The <a href="WikiProcessors.html" class="wiki">WikiProcessors</a> are
another kind of macros. They typically deal with alternate markup
formats and transformation of larger "blocks" of information (like
source code highlighting). They are used for processing the multiline
`{{{#!wiki-processor-name ... }}}` blocks.

Using Macros
------------

Macro calls are enclosed in two *square brackets*. Like Python
functions, macros can also have arguments, a comma separated list within
parentheses.

### Getting Detailed Help

The list of available macros and the full help can be obtained using the
MacroList macro, as seen
<a href="WikiMacros.html#AvailableMacros" class="wiki">below</a>.

A brief list can be obtained via `[[MacroList(*)]]` or `[[?]]`.

Detailed help on a specific macro can be obtained by passing it as an
argument to MacroList, e.g. `[[MacroList(MacroList)]]`, or, more
conveniently, by appending a question mark (`?`) to the macro's name,
like in `[[MacroList?]]`.

### Example

A list of 3 most recently changed wiki pages starting with 'Trac':

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div>                             |
| [[RecentChanges(Trac,3)]]         |                                   |
| ```                               | ### 03.11.2012                    |
|                                   |                                   |
|                                   | -   [TracIni](/wiki/TracIni)      |
|                                   |     ([diff](/wiki/TracIni?action= |
|                                   | diff&version=6))                  |
|                                   | -   [TracSyntaxColoring](/wiki/Tr |
|                                   | acSyntaxColoring)                 |
|                                   |     ([diff](/wiki/TracSyntaxColor |
|                                   | ing?action=diff&version=6))       |
|                                   | -   [TracAdmin](/wiki/TracAdmin)  |
|                                   |     ([diff](/wiki/TracAdmin?actio |
|                                   | n=diff&version=6))                |
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+
| ``` {.wiki}                       | <div class="trac-macrolist">      |
| [[RecentChanges?(Trac,3)]]        |                                   |
| ```                               | ### `[[RecentChanges]]`           |
|                                   |                                   |
|                                   | List all pages that have recently |
|                                   | been modified, ordered by the     |
|                                   | time they were last modified.     |
|                                   |                                   |
|                                   | This macro accepts two ordered    |
|                                   | arguments and a named argument.   |
|                                   | The named argument can be placed  |
|                                   | in any position within the        |
|                                   | argument list.                    |
|                                   |                                   |
|                                   | The first parameter is a prefix   |
|                                   | string: if provided, only pages   |
|                                   | with names that start with the    |
|                                   | prefix are included in the        |
|                                   | resulting list. If this parameter |
|                                   | is omitted, all pages are         |
|                                   | included in the list.             |
|                                   |                                   |
|                                   | The second parameter is the       |
|                                   | maximum number of pages to        |
|                                   | include in the list.              |
|                                   |                                   |
|                                   | The `group` parameter determines  |
|                                   | how the list is presented:        |
|                                   |                                   |
|                                   | `group=date`                      |
|                                   | :   The pages are presented in    |
|                                   |     bulleted lists that are       |
|                                   |     grouped by date (default).    |
|                                   |                                   |
|                                   | `group=none`                      |
|                                   | :   The pages are presented in a  |
|                                   |     single bulleted list.         |
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

</div>

</div>

</div>
