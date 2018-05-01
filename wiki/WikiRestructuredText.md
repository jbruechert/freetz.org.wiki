<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

reStructuredText Support in Trac
================================

Trac supports using *reStructuredText* (RST) as an alternative to wiki
markup in any context
<a href="WikiFormatting.html" class="wiki">WikiFormatting</a> is used.

From the reStucturedText webpage:

> "*reStructuredText is an easy-to-read, what-you-see-is-what-you-get
> plaintext markup syntax and parser system. It is useful for in-line
> program documentation (such as Python docstrings), for quickly
> creating simple web pages, and for standalone documents.
> reStructuredText is designed for extensibility for specific
> application domains.* "

If you want a file from your Subversion repository be displayed as
reStructuredText in Trac's source browser, set `text/x-rst` as value for
the Subversion property `svn:mime-type`. See
<a href="http://trac.edgewall.org/intertrac/source%3A/trunk/INSTALL" class="ext-link" title="source:/trunk/INSTALL in Trac project trac"><span class="icon">​</span>this example</a>.

### Requirements

Note that to activate RST support in Trac, the python docutils package
must be installed. If not already available on your operating system,
you can download it at the
<a href="http://docutils.sourceforge.net/rst.html" class="ext-link"><span class="icon">​</span>RST Website</a>.

Install docutils using `easy_install docutils`. Do not use the package
manager of your OS (e.g. `apt-get install python-docutils`), because
Trac will not find docutils then.

### More information on RST

-   reStructuredText Website —
    <a href="http://docutils.sourceforge.net/rst.html" class="ext-link"><span class="icon">​</span>http://docutils.sourceforge.net/rst.html</a>
-   RST Quick Reference —
    <a href="http://docutils.sourceforge.net/docs/rst/quickref.html" class="ext-link"><span class="icon">​</span>http://docutils.sourceforge.net/docs/rst/quickref.html</a>

------------------------------------------------------------------------

Using RST in Trac
-----------------

To specify that a block of text should be parsed using RST, use the
*rst* processor.

### <a href="/wiki/TracLinks" class="wiki">TracLinks</a> in reStructuredText

-   Trac provides a custom RST directive `trac::` to allow
    <a href="/wiki/TracLinks" class="wiki">TracLinks</a> from within RST
    text.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="document">            |
| {{{                               |                                   |
| #!rst                             | This is a reference to            |
| This is a reference to |a ticket| | <a href="/ticket/42" class="refer |
|                                   | ence external">#42</a>            |
| .. |a ticket| trac:: #42          |                                   |
| }}}                               | </div>                            |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

-   Trac allows an even easier way of creating
    <a href="/wiki/TracLinks" class="wiki">TracLinks</a> in RST, using
    the custom `:trac:` role.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="document">            |
| {{{                               |                                   |
| #!rst                             | This is a reference to ticket     |
| This is a reference to ticket `#1 | <a href="/ticket/12" class="refer |
| 2`:trac:                          | ence external">#12</a>            |
|                                   |                                   |
| To learn how to use Trac, see `Tr | To learn how to use Trac, see     |
| acGuide`:trac:                    | <a href="TracGuide.html" class="r |
| }}}                               | eference external">TracGuide</a>  |
| ```                               |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

> For a complete example of all uses of the `:trac:` role, please see
> <a href="/wiki/WikiRestructuredTextLinks" class="wiki">WikiRestructuredTextLinks</a>.

### Syntax highlighting in reStructuredText

There is a directive for doing
<a href="/wiki/TracSyntaxColoring" class="wiki">TracSyntaxColoring</a>
in RST as well. The directive is called code-block

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="document">            |
| {{{                               |                                   |
| #!rst                             | <div class="code">                |
|                                   |                                   |
| .. code-block:: python            |     class Test:                   |
|                                   |         def TestFunction(self):   |
|    class Test:                    |             pass                  |
|                                   |                                   |
|        def TestFunction(self):    | </div>                            |
|            pass                   |                                   |
|                                   | </div>                            |
| }}}                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Note the need to indent the code at least one character after the
`.. code-block` directive.

### Wiki Macros in reStructuredText

For doing <a href="WikiMacros.html" class="wiki">Wiki Macros</a> in RST
you use the same directive as for syntax highlighting i.e code-block.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="document">            |
| {{{                               |                                   |
| #!rst                             | <div>                             |
|                                   |                                   |
| .. code-block:: RecentChanges     | ### 03.11.2012                    |
|                                   |                                   |
|    Trac,3                         | -   [TracIni](/wiki/TracIni)      |
|                                   |     ([diff](/wiki/TracIni?action= |
| }}}                               | diff&version=6))                  |
| ```                               | -   [TracSyntaxColoring](/wiki/Tr |
|                                   | acSyntaxColoring)                 |
|                                   |     ([diff](/wiki/TracSyntaxColor |
|                                   | ing?action=diff&version=6))       |
|                                   | -   [TracAdmin](/wiki/TracAdmin)  |
|                                   |     ([diff](/wiki/TracAdmin?actio |
|                                   | n=diff&version=6))                |
|                                   |                                   |
|                                   | </div>                            |
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

Or a more concise Wiki Macro like syntax is also available, using the
`:code-block:` role:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="document">            |
| {{{                               |                                   |
| #!rst                             | <div>                             |
|                                   |                                   |
| :code-block:`RecentChanges:Trac,3 | ### 03.11.2012                    |
| `                                 |                                   |
| }}}                               | -   [TracIni](/wiki/TracIni)      |
| ```                               |     ([diff](/wiki/TracIni?action= |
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
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

### Bigger RST Example

The example below should be mostly self-explanatory:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div id="foobar-header"           |
| {{{                               | class="document">                 |
| #!rst                             |                                   |
| FooBar Header                     | reStructuredText is **nice**. It  |
| =============                     | has its own                       |
| reStructuredText is **nice**. It  | <a href="http://docutils.sourcefo |
| has its own webpage_.             | rge.net/rst.html" class="referenc |
|                                   | e external">webpage</a>.          |
| A table:                          |                                   |
|                                   | A table:                          |
| =====  =====  ======              |                                   |
|    Inputs     Output              | Inputs                            |
| ------------  ------              | Output                            |
|   A      B    A or B              | A                                 |
| =====  =====  ======              | B                                 |
| False  False  False               | A or B                            |
| True   False  True                | False                             |
| False  True   True                | False                             |
| True   True   True                | False                             |
| =====  =====  ======              | True                              |
|                                   | False                             |
| RST TracLinks                     | True                              |
| -------------                     | False                             |
|                                   | True                              |
| See also ticket `#42`:trac:.      | True                              |
|                                   | True                              |
| .. _webpage: http://docutils.sour | True                              |
| ceforge.net/rst.html              | True                              |
| }}}                               | <div id="rst-traclinks"           |
| ```                               | class="section">                  |
|                                   |                                   |
|                                   | RST TracLinks                     |
|                                   | =============                     |
|                                   |                                   |
|                                   | See also ticket                   |
|                                   | <a href="/ticket/42" class="refer |
|                                   | ence external">#42</a>.           |
|                                   |                                   |
|                                   | </div>                            |
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

------------------------------------------------------------------------

See also:
<a href="/wiki/WikiRestructuredTextLinks" class="wiki">WikiRestructuredTextLinks</a>,
<a href="WikiProcessors.html" class="wiki">WikiProcessors</a>,
<a href="WikiFormatting.html" class="wiki">WikiFormatting</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](/wiki/WikiRestructuredText?action=diff&version=6 "Version 6 von trac")
<a href="/timeline?from=2012-11-03T15%3A44%3A22Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.11.2012 15:44:22">vor 5 Jahren</a>]{}
[Zuletzt geändert am 03.11.2012 15:44:22]

</div>

</div>

</div>
