<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

<a href="WikiFormatting.html" class="wiki">WikiFormatting</a>
=============================================================

<div class="wiki-toc">

#### Inhaltsverzeichnis

-   <a href="TracGuide.html" class="False">Index</a>
-   <a href="/wiki/TracInstall" class="False">Installation</a>
-   <a href="/wiki/TracInterfaceCustomization" class="False">Customization</a>
-   <a href="/wiki/TracPlugins" class="False">Plugins</a>
-   <a href="/wiki/TracUpgrade" class="False">Upgrading</a>
-   <a href="/wiki/TracIni" class="False">Configuration</a>
-   <a href="/wiki/TracAdmin" class="False">Administration</a>
-   <a href="/wiki/TracBackup" class="False">Backup</a>
-   <a href="/wiki/TracLogging" class="False">Logging</a>
-   <a href="/wiki/TracPermissions" class="False">Permissions</a>
-   <a href="/wiki/TracWiki" class="False">The Wiki</a>
-   <a href="WikiFormatting.html" class="False">Wiki Formatting</a>
-   <a href="/wiki/TracTimeline" class="False">Timeline</a>
-   <a href="/wiki/TracBrowser" class="False">Repository Browser</a>
-   <a href="/wiki/TracRevisionLog" class="False">Revision Log</a>
-   <a href="/wiki/TracChangeset" class="False">Changesets</a>
-   <a href="/wiki/TracTickets" class="False">Tickets</a>
-   <a href="/wiki/TracWorkflow" class="False">Workflow</a>
-   <a href="/wiki/TracRoadmap" class="False">Roadmap</a>
-   <a href="/wiki/TracQuery" class="False">Ticket Queries</a>
-   <a href="/wiki/TracBatchModify" class="False">Batch Modify</a>
-   <a href="/wiki/TracReports" class="False">Reports</a>
-   <a href="/wiki/TracRss" class="False">RSS Support</a>
-   <a href="/wiki/TracNotification" class="False">Notification</a>

</div>

Wiki markup is a core feature in Trac, tightly integrating all the other
parts of Trac into a flexible and powerful whole.

Trac has a built in small and powerful wiki rendering engine. This wiki
engine implements an ever growing subset of the commands from other
popular Wikis, especially
<a href="http://moinmo.in/" class="ext-link"><span class="icon">​</span>MoinMoin</a>
and
<a href="http://trac.edgewall.org/intertrac/WikiCreole" class="ext-link" title="WikiCreole in Trac project trac"><span class="icon">​</span>WikiCreole</a>.

This page will give you an in-depth explanation of the wiki markup
available anywhere
<a href="WikiFormatting.html" class="wiki">WikiFormatting</a> is
allowed.

The *Cheat sheet* below gives you a quick overview for the most common
syntax, each link in the *Category* column will lead you to the more
detailed explanation later in this page.

A few other wiki pages present the advanced features of the Trac wiki
markup in more depth:

-   <a href="/wiki/TracLinks" class="wiki">TracLinks</a> covers all the
    possible ways to refer precisely to any Trac resource or parts
    thereof,
-   <a href="/wiki/WikiPageNames" class="wiki">WikiPageNames</a> talks
    about the various names a wiki page can take,
    <a href="/wiki/CamelCase" class="wiki">CamelCase</a> or not
-   <a href="WikiMacros.html" class="wiki">WikiMacros</a> lists the
    macros available for generating dynamic content,
-   <a href="WikiProcessors.html" class="wiki">WikiProcessors</a> and
    <a href="/wiki/WikiHtml" class="wiki">WikiHtml</a> details how parts
    of the wiki text can be processed in special ways

Cheat sheet
-----------

**Category**
**Wiki Markup**
**Display**
<a href="WikiFormatting.html#FontStyles" class="wiki">Font Styles</a>

`'''bold'''`, `''italic''`, `'''''Wikipedia style'''''`
**bold**, *italic*, ***Wikipedia style***
`` `monospaced (''other markup ignored'')` ``
`monospaced (''other markup ignored'')`
`**bold**`, `//italic//`, `**//!WikiCreole style//**`
**bold**, *italic*, ***WikiCreole style***
<a href="WikiFormatting.html#Headings" class="wiki">Headings</a>
``` {.wiki}
== Level 2 ==
=== Level 3 ^([#hn note])^
```

Level 2
-------

### Level 3 ^(<a href="WikiFormatting.html#hn" class="wiki">note</a>)^

<a href="WikiFormatting.html#Paragraphs" class="wiki">Paragraphs</a>
``` {.wiki}
First paragraph
on multiple lines.

Second paragraph.
```

First paragraph on multiple lines.

Second paragraph.

<a href="WikiFormatting.html#Lists" class="wiki">Lists</a>
``` {.wiki}
* bullets list
  on multiple lines
  1. nested list
    a. different numbering 
       styles
```

-   bullets list on multiple lines
    1.  nested list
        1.  different numbering styles

<a href="WikiFormatting.html#DefinitionLists" class="wiki">Definition Lists</a>

``` {.wiki}
 term:: definition on
        multiple lines
```

term
:   definition on multiple lines

<a href="WikiFormatting.html#PreformattedText" class="wiki">Preformatted Text</a>
``` {.wiki}
{{{
multiple lines, ''no wiki''
      white space respected
}}}
```

``` {.wiki}
multiple lines, ''no wiki''
      white space respected
```

<a href="WikiFormatting.html#Blockquotes" class="wiki">Blockquotes</a>
``` {.wiki}
  if there's some leading
  space the text is quoted
```

> if there's some leading space the text is quoted

<a href="WikiFormatting.html#DiscussionCitations" class="wiki">Discussion Citations</a>
``` {.wiki}
>> ... (I said)
> (he replied)
```

> > … (I said)
>
> (he replied)

<a href="WikiFormatting.html#Tables" class="wiki">Tables</a>
``` {.wiki}
||= Table Header =|| Cell ||
||||  (details below)  ||
```

Table Header
Cell
(details below)
<a href="WikiFormatting.html#Links" class="wiki">Links</a>

`http://trac.edgewall.org`
<a href="http://trac.edgewall.org" class="ext-link"><span class="icon">​</span>http://trac.edgewall.org</a>
`WikiFormatting (CamelCase)`
<a href="WikiFormatting.html" class="wiki">WikiFormatting</a>
(<a href="/wiki/CamelCase" class="wiki">CamelCase</a>)
<a href="WikiFormatting.html#TracLinks" class="wiki">TracLinks</a>

`wiki:WikiFormatting`, `wiki:"WikiFormatting"`
<a href="WikiFormatting.html" class="wiki">wiki:WikiFormatting</a>,
<a href="WikiFormatting.html" class="wiki">wiki:&quot;WikiFormatting&quot;</a>
`#1 (ticket)`, `[1] (changeset)`, `{1} (report)`
<a href="/ticket/1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">#1</a>
(ticket),
<a href="/changeset/1" class="changeset" title="initial upload">[1]</a>
(changeset), <a href="/report/1" class="report">{1}</a> (report)
`ticket:1, ticket:1#comment:1`
<a href="/ticket/1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">ticket:1</a>,
<a href="/ticket/1#comment:1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">ticket:1#comment:1</a>
`Ticket [ticket:1]`, `[ticket:1 ticket one]`
Ticket
<a href="/ticket/1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">1</a>,
<a href="/ticket/1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">ticket one</a>
`Ticket [[ticket:1]]`, `[[ticket:1|ticket one]]`
Ticket
<a href="/ticket/1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">1</a>,
<a href="/ticket/1" class="closed ticket" title="defect: WOL-Interface (closed: fixed)">ticket one</a>
<a href="WikiFormatting.html#SettingAnchors" class="wiki">Setting Anchors</a>

`[=#point1 (1)] First...`
[(1)] First…
`see [#point1 (1)]`
see <a href="WikiFormatting.html#point1" class="wiki">(1)</a>
<a href="WikiFormatting.html#Escaping" class="wiki">Escaping Markup</a>

`!'' doubled quotes`
'' doubled quotes
`!wiki:WikiFormatting`, `!WikiFormatting`
wiki:WikiFormatting, WikiFormatting
`` ` ```{{{-}}}``` ` ``` triple curly brackets`
`{{{-}}}` triple curly brackets
<a href="WikiFormatting.html#Images" class="wiki">Images</a>
`[[Image(`*link*`)]]`
[![trac\_logo\_mini.png](../chrome/common/trac_logo_mini.png "trac_logo_mini.png")](../chrome/common/trac_logo_mini.png)
<a href="WikiFormatting.html#Macros" class="wiki">Macros</a>

`[[MacroList(*)]]`
*(short list of all available macros)*
`[[Image?]]`
*(help for the Image macro)*
<a href="WikiFormatting.html#Processors" class="wiki">Processors</a>
``` {.wiki}
{{{
#!div style="font-size: 80%"
Code highlighting:
  {{{#!python
  hello = lambda: "world"
  }}}
}}}
```

<div class="wikipage" style="font-size: 80%">

Code highlighting:

<div class="code">

    hello = lambda: "world"

</div>

</div>

<a href="WikiFormatting.html#Comments" class="wiki">Comments</a>
``` {.wiki}
{{{#!comment
Note to Editors: ...
}}}
```

<a href="WikiFormatting.html#Miscellaneous" class="wiki">Miscellaneous</a>
``` {.wiki}
Line [[br]] break 
Line \\ break
----
```

Line\
break Line\
break

------------------------------------------------------------------------

Font Styles
-----------

The Trac wiki supports the following font styles:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | -   **bold**, **triple quotes ''' |
|  * '''bold''',                    |     can be bold too if prefixed   |
|    ''' triple quotes !'''         |     by !** ,                      |
|    can be bold too if prefixed by | -   *italic*                      |
|  ! ''',                           | -   ***bold italic*** or *italic  |
|  * ''italic''                     |     and **italic bold***          |
|  * '''''bold italic''''' or ''ita | -   [underline]                   |
| lic and                           | -   `monospace` or `monospace`    |
|    ''' italic bold ''' ''         |     (hence `{{{` or `` ` ``       |
|  * __underline__                  |     quoting)                      |
|  * {{{monospace}}} or `monospace` | -   ~~strike-through~~            |
|    (hence `{{{` or {{{`}}} quotin | -   ^superscript^                 |
| g)                                | -   ~subscript~                   |
|  * ~~strike-through~~             | -   **also bold**, *italic as     |
|  * ^superscript^                  |     well*, and ***bold italic***  |
|  * ,,subscript,,                  |     ** *(since 0.12)*             |
|  * **also bold**, //italic as wel |                                   |
| l//,                              |                                   |
|    and **'' bold italic **'' //(s |                                   |
| ince 0.12)//                      |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Notes:

-   `{{{...}}}` and `` `...` `` commands not only select a monospace
    font, but also treat their content as verbatim text, meaning that no
    further wiki processing is done on this text.
-   ` ! ` tells wiki parser to not take the following characters as wiki
    format, so pay attention to put a space after !, e.g. when ending
    bold.
-   all the font styles marks have to be used in opening/closing pairs,
    and they must nest properly (in particular, an `''` italic can't be
    paired with a `//` one, and `'''` can't be paired with `**`)

Headings
--------

You can create heading by starting a line with one up to six *equal*
characters ("=") followed by a single space and the headline text.

[] The headline text can be followed by the same number of "="
characters, but this is no longer mandatory.

Finally, the heading might optionally be followed by an explicit id. If
not, an implicit but nevertheless readable id will be generated.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="wikipage">            |
| = Heading =                       |                                   |
| == Subheading                     | Heading                           |
| === About ''this'' ===            | =======                           |
| === Explicit id === #using-explic |                                   |
| it-id-in-heading                  | Subheading                        |
| == Subheading #sub2               | ----------                        |
| ```                               |                                   |
|                                   | ### About *this*                  |
|                                   |                                   |
|                                   | ### Explicit id                   |
|                                   |                                   |
|                                   | Subheading                        |
|                                   | ----------                        |
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

Paragraphs
----------

A new text paragraph is created whenever two blocks of text are
separated by one or more empty lines.

A forced line break can also be inserted, using:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | > Line 1\                         |
| Line 1[[BR]]Line 2                | > Line 2                          |
| ```                               |                                   |
|                                   | > Paragraph one                   |
| ``` {.wiki}                       |                                   |
| Paragraph                         | > Paragraph two                   |
| one                               |                                   |
|                                   |                                   |
| Paragraph                         |                                   |
| two                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Lists
-----

The wiki supports both ordered/numbered and unordered lists.

Example:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | -   Item 1                        |
|  * Item 1                         |     -   Item 1.1                  |
|    * Item 1.1                     |         -   Item 1.1.1            |
|       * Item 1.1.1                |         -   Item 1.1.2            |
|       * Item 1.1.2                |         -   Item 1.1.3            |
|       * Item 1.1.3                |     -   Item 1.2                  |
|    * Item 1.2                     | -   Item 2                        |
|  * Item 2                         |                                   |
| - items can start at the beginnin | <!-- -->                          |
| g of a line                       |                                   |
|   and they can span multiple line | -   items can start at the        |
| s                                 |     beginning of a line and they  |
|   - be careful though to continue |     can span multiple lines       |
|  the line                         |     -   be careful though to      |
|   with the appropriate indentatio |         continue the line with    |
| n, otherwise                      |         the appropriate           |
| that will start a new paragraph.. |         indentation, otherwise    |
| .                                 |                                   |
|                                   | that will start a new paragraph…  |
|  1. Item 1                        |                                   |
|    a. Item 1.a                    | 1.  Item 1                        |
|    a. Item 1.b                    |     1.  Item 1.a                  |
|       i. Item 1.b.i               |     2.  Item 1.b                  |
|       i. Item 1.b.ii              |         1.  Item 1.b.i            |
|  1. Item 2                        |         2.  Item 1.b.ii           |
| And numbered lists can also be re | 2.  Item 2                        |
| started                           |                                   |
| with an explicit number:          | And numbered lists can also be    |
|  3. Item 3                        | restarted with an explicit        |
| ```                               | number:                           |
|                                   |                                   |
|                                   | 3.  Item 3                        |
+-----------------------------------+-----------------------------------+

Definition Lists
----------------

The wiki also supports definition lists.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | llama                             |
|  llama::                          | :   some kind of mammal, with     |
|    some kind of mammal, with hair |     hair                          |
|  ppython::                        |                                   |
|    some kind of reptile, without  | ppython                           |
| hair                              | :   some kind of reptile, without |
|    (can you spot the typo?)       |     hair (can you spot the typo?) |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Note that you need a space in front of the defined term.

Preformatted Text
-----------------

Block containing preformatted text are suitable for source code
snippets, notes and examples. Use three *curly braces* wrapped around
the text to define a block quote. The curly braces need to be on a
separate line.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | ``` {.wiki}                       |
| {{{                               | def HelloWorld():                 |
| def HelloWorld():                 |     print '''Hello World'''       |
|     print '''Hello World'''       | ```                               |
| }}}                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Note that this kind of block is also used for selecting lines that
should be processed through
<a href="WikiProcessors.html" class="wiki">WikiProcessors</a>.

Blockquotes
-----------

In order to mark a paragraph as blockquote, indent that paragraph with
two spaces.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | Paragraph                         |
| Paragraph                         |                                   |
|   This text is a quote from someo | > This text is a quote from       |
| ne else.                          | > someone else.                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Discussion Citations
--------------------

To delineate a citation in an ongoing discussion thread, such as the
ticket comment area, e-mail-like citation marks ("&gt;", "&gt;&gt;",
etc.) may be used.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | > > Someone's original text       |
| >> Someone's original text        | >                                 |
| > Someone else's reply text       | > Someone else's reply text       |
| >  - which can be any kind of Wik | >                                 |
| i markup                          | > -   which can be any kind of    |
| My reply text                     | >     Wiki markup                 |
| ```                               |                                   |
|                                   | My reply text                     |
+-----------------------------------+-----------------------------------+

Tables
------

### Simple Tables

Simple tables can be created like this:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       |   -------- -------- --------      |
| ||Cell 1||Cell 2||Cell 3||        |   Cell 1   Cell 2   Cell 3        |
| ||Cell 4||Cell 5||Cell 6||        |   Cell 4   Cell 5   Cell 6        |
| ```                               |   -------- -------- --------      |
+-----------------------------------+-----------------------------------+

Cell headings can be specified by wrapping the content in a pair of '='
characters. Note that the '=' characters have to stick to the cell
separators, like this:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       |   ------ -------- -----------     |
| ||        ||= stable =||= latest  |          stable   latest          |
| =||                               |   0.10   0.10.5   0.10.6dev       |
| ||= 0.10 =||  0.10.5  || 0.10.6de |   0.11   0.11.6   0.11.7dev       |
| v||                               |   ------ -------- -----------     |
| ||= 0.11 =||  0.11.6  || 0.11.7de |                                   |
| v||                               |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Finally, specifying an empty cell means that the next non empty cell
will span the empty cells. For example:

Wiki Markup
Display
``` {.wiki}
|| 1 || 2 || 3 ||
|||| 1-2 || 3 ||
|| 1 |||| 2-3 ||
|||||| 1-2-3 ||
```

1
2
3
1-2
3
1
2-3
1-2-3
Note that if the content of a cell "sticks" to one side of the cell and
only one, then the text will be aligned on that side. Example:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       |   Text                Numbers     |
| ||=Text =||= Numbers =||          |   ------------------- ---------   |
| ||left align    ||        1.0||   |   left align          1.0         |
| ||  center      ||        4.5||   |   center              4.5         |
| ||      right align||     4.5||   |   right align         4.5         |
| || default alignment ||   2.5||   |   default alignment   2.5         |
| ||default||         2.5||         |   default             2.5         |
| ||  default ||      2.5||         |   default             2.5         |
| || default ||       2.5||         |   default             2.5         |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

If contrary to the example above, the cells in your table contain more
text, it might be convenient to spread a table row over multiple lines
of markup. The `\` character placed at the end of a line after a cell
separator tells Trac to not start a new row for the cells on the next
line.

+-----------------------------------------------------------------------+
| Wiki Markup                                                           |
+=======================================================================+
| ``` {.wiki}                                                           |
| || this is column 1 [http://trac.edgewall.org/newticket new ticket] | |
| | \                                                                   |
| || this is column 2 [http://trac.edgewall.org/roadmap the road ahead] |
|  || \                                                                 |
| || that's column 3 and last one ||                                    |
| ```                                                                   |
+-----------------------------------------------------------------------+
| Display                                                               |
+-----------------------------------------------------------------------+
|   ------------------------------------------------------------------- |
| ------------------------------------------------------- ------------- |
| --------------------------------------------------------------------- |
| ------------------------------------------ -------------------------- |
| ----                                                                  |
|   this is column 1 <a href="http://trac.edgewall.org/newticket" class |
| ="ext-link"><span class="icon">​</span>new ticket</a>   this is colum |
| n 2 <a href="http://trac.edgewall.org/roadmap" class="ext-link"><span |
|  class="icon">​</span>the road ahead</a>   that's column 3 and last o |
| ne                                                                    |
|   ------------------------------------------------------------------- |
| ------------------------------------------------------- ------------- |
| --------------------------------------------------------------------- |
| ------------------------------------------ -------------------------- |
| ----                                                                  |
+-----------------------------------------------------------------------+

### Complex Tables

If the possibilities offered by the simple "pipe"-based markup for
tables described above are not enough for your needs, you can create
more elaborated tables by using
<a href="WikiFormatting.html#Processors-example-tables" class="wiki">WikiProcessor based tables</a>.

Links
-----

Hyperlinks are automatically created for
<a href="/wiki/WikiPageNames" class="wiki">WikiPageNames</a> and URLs.
WikiPageLinks can be disabled by prepending an exclamation mark "!"
character, such as `!WikiPageLink`.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <a href="TitleIndex.html" class=" |
| TitleIndex, http://www.edgewall.c | wiki">TitleIndex</a>,             |
| om/, !NotAlink                    | <a href="http://www.edgewall.com/ |
| ```                               | " class="ext-link"><span class="i |
|                                   | con">​</span>http://www.edgewall. |
|                                   | com/</a>,                         |
|                                   | NotAlink                          |
+-----------------------------------+-----------------------------------+

Links can be given a more descriptive title by writing the link followed
by a space and a title and all this inside square brackets. If the
descriptive title is omitted, then the explicit prefix is discarded,
unless the link is an external link. This can be useful for wiki pages
not adhering to the
<a href="/wiki/WikiPageNames" class="wiki">WikiPageNames</a> convention.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | -   <a href="http://www.edgewall. |
|  * [http://www.edgewall.com Edgew | com" class="ext-link"><span class |
| all Software]                     | ="icon">​</span>Edgewall Software |
|  * [wiki:TitleIndex Title Index]  | </a>                              |
|  * [wiki:TitleIndex]              | -   <a href="TitleIndex.html" cla |
|  * [wiki:ISO9000]                 | ss="wiki">Title Index</a>         |
| ```                               | -   <a href="TitleIndex.html" cla |
|                                   | ss="wiki">TitleIndex</a>          |
|                                   | -   [ISO9000?]                    |
+-----------------------------------+-----------------------------------+

Following the
<a href="http://trac.edgewall.org/intertrac/WikiCreole" class="ext-link" title="WikiCreole in Trac project trac"><span class="icon">​</span>WikiCreole</a>
trend, the descriptive title can also be specified by writing the link
followed by a pipe ('|') and a title and all this inside *double* square
brackets.

+-----------------------------------+-----------------------------------+
| ``` {.wiki}                       | -   <a href="http://www.edgewall. |
|  * [[http://www.edgewall.com|Edge | com" class="ext-link"><span class |
| wall Software]]                   | ="icon">​</span>Edgewall Software |
|  * [[wiki:TitleIndex|Title Index] | </a>                              |
| ]                                 | -   <a href="TitleIndex.html" cla |
|    or even [[TitleIndex|Title Ind | ss="wiki">Title Index</a>         |
| ex]]                              |     or even                       |
|  * [[wiki:TitleIndex]]            |     <a href="TitleIndex.html" cla |
|    ''' but not ![[TitleIndex]]! ' | ss="wiki">Title Index</a>         |
| ''                                | -   <a href="TitleIndex.html" cla |
|  * [[ISO9000]]                    | ss="wiki">TitleIndex</a>          |
| ```                               |     **but not                     |
|                                   |     \[\[TitleIndex\]\]!**         |
|                                   | -   [ISO9000?]                    |
+-----------------------------------+-----------------------------------+

**Note**: the
<a href="http://trac.edgewall.org/intertrac/WikiCreole" class="ext-link" title="WikiCreole in Trac project trac"><span class="icon">​</span>WikiCreole</a>
style for links is quick to type and certainly looks familiar as it's
the one used on Wikipedia and in many other wikis. Unfortunately it
conflicts with the syntax for
<a href="WikiFormatting.html#Macros" class="wiki">macros</a>. So in the
rare case when you need to refer to a page which is named after a macro
(typical examples being
<a href="TitleIndex.html" class="wiki">TitleIndex</a>,
<a href="/wiki/InterTrac" class="wiki">InterTrac</a> and
<a href="/wiki/InterWiki" class="wiki">InterWiki</a>), by writing
`[[TitleIndex]]` you will actually call the macro instead of linking to
the page.

Trac Links
----------

Wiki pages can link directly to other parts of the Trac system. Pages
can refer to tickets, reports, changesets, milestones, source files and
other Wiki pages using the following notations:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | -   Tickets:                      |
|  * Tickets: #1 or ticket:1        |     <a href="/ticket/1" class="cl |
|  * Reports: {1} or report:1       | osed ticket" title="defect: WOL-I |
|  * Changesets: r1, [1] or changes | nterface (closed: fixed)">#1</a>  |
| et:1                              |     or                            |
|  * ...                            |     <a href="/ticket/1" class="cl |
|  * targeting other Trac instances | osed ticket" title="defect: WOL-I |
| ,                                 | nterface (closed: fixed)">ticket: |
|    so called InterTrac links:     | 1</a>                             |
|    - Tickets: #Trac1 or Trac:tick | -   Reports:                      |
| et:1                              |     <a href="/report/1" class="re |
|    - Changesets: [Trac1] or Trac: | port">{1}</a>                     |
| changeset:1                       |     or                            |
| ```                               |     <a href="/report/1" class="re |
|                                   | port">report:1</a>                |
|                                   | -   Changesets:                   |
|                                   |     <a href="/changeset/1" class= |
|                                   | "changeset" title="initial upload |
|                                   | ">r1</a>,                         |
|                                   |     <a href="/changeset/1" class= |
|                                   | "changeset" title="initial upload |
|                                   | ">[1]</a>                         |
|                                   |     or                            |
|                                   |     <a href="/changeset/1" class= |
|                                   | "changeset" title="initial upload |
|                                   | ">changeset:1</a>                 |
|                                   | -   …                             |
|                                   | -   targeting other Trac          |
|                                   |     instances, so called          |
|                                   |     <a href="/wiki/InterTrac" cla |
|                                   | ss="wiki">InterTrac</a>           |
|                                   |     links:                        |
|                                   |     -   Tickets: \#Trac1 or       |
|                                   |         Trac:ticket:1             |
|                                   |     -   Changesets: \[Trac1\] or  |
|                                   |         Trac:changeset:1          |
+-----------------------------------+-----------------------------------+

There are many more flavors of Trac links, see
<a href="/wiki/TracLinks" class="wiki">TracLinks</a> for more in-depth
information and a reference for all the default link resolvers.

Setting Anchors
---------------

An anchor, or more correctly speaking, an
<a href="http://www.w3.org/TR/REC-html40/struct/links.html#h-12.2.1" class="ext-link"><span class="icon">​</span>anchor name</a>
can be added explicitly at any place in the Wiki page, in order to
uniquely identify a position in the document:

``` {.wiki}
[=#point1]
```

This syntax was chosen to match the format for explicitly naming the
header id
<a href="WikiFormatting.html#Headings" class="wiki">documented above</a>.
For example:

``` {.wiki}
== Long title == #title
```

It's also very close to the syntax for the corresponding link to that
anchor:

``` {.wiki}
[#point1]
```

Optionally, a label can be given to the anchor:

``` {.wiki}
[[=#point1 '''Point 1''']]
```

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | > <a href="WikiFormatting.html#po |
| [#point2 jump to the second point | int2" class="wiki">jump to the se |
| ]                                 | cond point</a>                    |
|                                   |                                   |
| ...                               | > …                               |
|                                   |                                   |
| Point2:  [=#point2] Jump here     | > Point2: [] Jump here            |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

For more complex anchors (e.g. when a custom title is wanted), one can
use the Span macro, e.g.
`[[span(id=point2, class=wikianchor, title=Point 2, ^(2)^)]]`.

Escaping Links, <a href="/wiki/WikiPageNames" class="wiki">WikiPageNames</a> and other Markup
---------------------------------------------------------------------------------------------

You may avoid making hyperlinks out of
<a href="/wiki/TracLinks" class="wiki">TracLinks</a> by preceding an
expression with a single "!" (exclamation mark).

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | > NoHyperLink \#42 is not a link  |
|  !NoHyperLink                     |                                   |
|  !#42 is not a link               | Various forms of escaping for     |
| ```                               | list markup:                      |
|                                   |                                   |
| ``` {.wiki}                       | > `-` escaped minus sign\         |
| Various forms of escaping for lis | > ``1. escaped number\            |
| t markup:                         | > `*` escaped asterisk sign       |
|  `-` escaped minus sign \\        |                                   |
|  ``1. escaped number  \\          |                                   |
|  {{{*}}} escaped asterisk sign    |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Images
------

Urls ending with `.png`, `.gif` or `.jpg` are no longer automatically
interpreted as image links, and converted to `<img>` tags.

You now have to use the \[\[Image\]\] macro. The simplest way to include
an image is to upload it as attachment to the current page, and put the
filename in a macro call like `[[Image(picture.gif)]]`.

In addition to the current page, it is possible to refer to other
resources:

-   `[[Image(wiki:WikiFormatting:picture.gif)]]` (referring to
    attachment on another page)
-   `[[Image(ticket:1:picture.gif)]]` (file attached to a ticket)
-   `[[Image(htdocs:picture.gif)]]` (referring to a file inside the
    <a href="/wiki/TracEnvironment" class="wiki">environment</a>
    `htdocs` directory)
-   `[[Image(source:/trunk/trac/htdocs/trac_logo_mini.png)]]` (a file in
    repository)

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | [![trac\_logo\_mini.png](../chrom |
| [[Image(htdocs:../common/trac_log | e/common/trac_logo_mini.png "trac |
| o_mini.png)]]                     | _logo_mini.png")](../chrome/commo |
| ```                               | n/trac_logo_mini.png)             |
+-----------------------------------+-----------------------------------+

See <a href="WikiMacros.html" class="wiki">WikiMacros</a> for further
documentation on the `[[Image()]]` macro, which has several useful
options (`title=`, `link=`, etc.)

Macros
------

Macros are *custom functions* to insert dynamic content in a page.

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

See <a href="WikiMacros.html" class="wiki">WikiMacros</a> for more
information, and a list of installed macros.

The detailed help for a specific macro can also be obtained more
directly by appending a "?" to the macro name.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | <div class="trac-macrolist">      |
| [[MacroList?]]                    |                                   |
| ```                               | ### `[[MacroList]]`               |
|                                   |                                   |
|                                   | Display a list of all installed   |
|                                   | Wiki macros, including            |
|                                   | documentation if available.       |
|                                   |                                   |
|                                   | Optionally, the name of a         |
|                                   | specific macro can be provided as |
|                                   | an argument. In that case, only   |
|                                   | the documentation for that macro  |
|                                   | will be rendered.                 |
|                                   |                                   |
|                                   | Note that this macro will not be  |
|                                   | able to display the documentation |
|                                   | of macros if the `PythonOptimize` |
|                                   | option is enabled for             |
|                                   | mod\_python!                      |
|                                   |                                   |
|                                   | </div>                            |
+-----------------------------------+-----------------------------------+

Processors
----------

Trac supports alternative markup formats using
<a href="WikiProcessors.html" class="wiki">WikiProcessors</a>. For
example, processors are used to write pages in
<a href="WikiRestructuredText.html" class="wiki">reStructuredText</a> or
<a href="/wiki/WikiHtml" class="wiki">HTML</a>.

Wiki Markup
Display
> [Example 1:] HTML

``` {.wiki}
{{{
#!html
<h1 style="text-align: right; color: blue">
 HTML Test
</h1>
}}}
```

HTML Test
=========

> [Example 2:] Code Highlighting

``` {.wiki}
{{{
#!python
class Test:

    def __init__(self):
        print "Hello World"
if __name__ == '__main__':
   Test()
}}}
```

<div class="code">

    class Test:
        def __init__(self):
            print "Hello World"
    if __name__ == '__main__':
       Test()

</div>

> [Example 3:] Complex Tables

``` {.wiki}
{{{#!th rowspan=4 align=justify
With the `#td` and `#th` processors,
table cells can contain any content:
}}}
|----------------
{{{#!td
  - lists
  - embedded tables
  - simple multiline content
}}}
|----------------
{{{#!td
As processors can be easily nested, 
so can be tables:
  {{{#!th
  Example:
  }}}
  {{{#!td style="background: #eef"
  || must be at the third level now... ||
  }}}
}}}
|----------------
{{{#!td
Even when you don't have complex markup,
this form of table cells can be convenient
to write content on multiple lines.
}}}
```

With the `#td` and `#th` processors, table cells can contain any
content:

-   lists
-   embedded tables
-   simple multiline content

As processors can be easily nested, so can be tables:

+-----------------------------------+-----------------------------------+
| Example:                          |   ------------------------------- |
|                                   | --                                |
|                                   |   must be at the third level now… |
|                                   |   ------------------------------- |
|                                   | --                                |
+-----------------------------------+-----------------------------------+

Even when you don't have complex markup, this form of table cells can be
convenient to write content on multiple lines.

See <a href="WikiProcessors.html" class="wiki">WikiProcessors</a> for
more information.

Comments
--------

Comments can be added to the plain text. These will not be rendered and
will not display in any other format than plain text.

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | > Nothing to                      |
| Nothing to                        | >                                 |
| {{{                               | > see                             |
| #!comment                         | > ![;-)](../chrome/wikiextras-ico |
| Your comment for editors here     | ns-16/smiley-wink.png)            |
| }}}                               |                                   |
| see ;-)                           |                                   |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+

Miscellaneous
-------------

An horizontal line can be used to separated different parts of your
page:

+-----------------------------------+-----------------------------------+
| Wiki Markup                       | Display                           |
+===================================+===================================+
| ``` {.wiki}                       | Four or more dashes will be       |
| Four or more dashes will be repla | replaced by an horizontal line    |
| ced                               | (&lt;HR&gt;)                      |
| by an horizontal line (<HR>)      |                                   |
| ----                              | --------------------------------- |
| See?                              | --------------------------------- |
| ```                               | ------                            |
|                                   |                                   |
|                                   | See?                              |
+-----------------------------------+-----------------------------------+
| ``` {.wiki}                       | "macro" style\                    |
| "macro" style [[br]] line break   | line break                        |
| ```                               |                                   |
+-----------------------------------+-----------------------------------+
| ``` {.wiki}                       | WikiCreole style\                 |
| !WikiCreole style \\ line\\break  | line\                             |
| ```                               | break                             |
+-----------------------------------+-----------------------------------+

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](/wiki/WikiFormatting?action=diff&version=6 "Version 6 von trac")
<a href="/timeline?from=2012-11-03T15%3A44%3A22Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.11.2012 15:44:22">vor 5 Jahren</a>]{}
[Zuletzt geändert am 03.11.2012 15:44:22]

</div>

</div>

</div>
