<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Wiki Processors
===============

Processors are <a href="WikiMacros.html" class="wiki">WikiMacros</a>
designed to provide alternative markup formats for the
<a href="/wiki/TracWiki" class="wiki">Wiki engine</a>. Processors can be
thought of as *macro functions to process user-edited text*.

Wiki processors can be used in any Wiki text throughout Trac, for
various different purposes, like:

-   <a href="WikiProcessors.html#CodeHighlightingSupport" class="wiki">syntax highlighting</a>
    or for rendering text verbatim,
-   rendering
    <a href="WikiProcessors.html#HTMLrelated" class="wiki">Wiki markup inside a context</a>,
    like inside &lt;div&gt; blocks or &lt;span&gt; or within &lt;td&gt;
    or &lt;th&gt; table cells,
-   using an alternative markup syntax, like
    <a href="/wiki/WikiHtml" class="wiki">raw HTML</a> and
    <a href="WikiRestructuredText.html" class="wiki">Restructured Text</a>,
    or
    <a href="http://www.textism.com/tools/textile/" class="ext-link"><span class="icon">​</span>textile</a>

Using Processors
----------------

To use a processor on a block of text, first delimit the lines using a
Wiki *code block*:

``` {.wiki}
{{{
The lines
that should be processed...
}}}
```

Immediately after the `{{{` or on the line just below, add `#!` followed
by the *processor name*.

``` {.wiki}
{{{
#!processorname
The lines
that should be processed...
}}}
```

This is the "shebang" notation, familiar to most UNIX users.

Besides their content, some Wiki processors can also accept
*parameters*, which are then given as `key=value` pairs after the
processor name, on the same line. If `value` has to contain space, as
it's often the case for the style parameter, a quoted string can be used
(`key="value with space"`).

As some processors are meant to process Wiki markup, it's quite possible
to *nest* processor blocks. You may want to indent the content of nested
blocks for increased clarity, this extra indentation will be ignored
when processing the content.

Examples
--------

Wiki Markup
Display
> [Example 1]: Inserting raw HTML

``` {.wiki}
{{{
#!html
<h1 style="color: grey">This is raw HTML</h1>
}}}
```

This is raw HTML
================

> [Example 2]: Highlighted Python code in a &lt;div&gt; block with
> custom style

``` {.wiki}
{{{#!div style="background: #ffd; border: 3px ridge"

This is an example of embedded "code" block:

  {{{
  #!python
  def hello():
      return "world"
  }}}

}}}
```

<div class="wikipage" style="background: #ffd; border: 3px ridge">

This is an example of embedded "code" block:

<div class="code">

    def hello():
        return "world"

</div>

</div>

> [Example 3]: Searching tickets from a wiki page, by keywords.

``` {.wiki}
{{{
#!html
<form action="/query" method="get"><div>
<input type="text" name="keywords" value="~" size="30"/>
<input type="submit" value="Search by Keywords"/>
<!-- To control what fields show up use hidden fields
<input type="hidden" name="col" value="id"/>
<input type="hidden" name="col" value="summary"/>
<input type="hidden" name="col" value="status"/>
<input type="hidden" name="col" value="milestone"/>
<input type="hidden" name="col" value="version"/>
<input type="hidden" name="col" value="owner"/>
<input type="hidden" name="col" value="priority"/>
<input type="hidden" name="col" value="component"/>
-->
</div></form>
}}}
```

<div>

</div>

Available Processors
--------------------

The following processors are included in the Trac distribution:

**`#!default`**
Present the text verbatim in a preformatted text block. This is the same
as specifying *no* processor name (and no `#!`)
**`#!comment`**
Do not process the text in this section (i.e. contents exist only in the
plain text - not in the rendered page).
**HTML related**
**`#!html`**
Insert custom HTML in a wiki page.
**`#!htmlcomment`**
Insert an HTML comment in a wiki page (*since 0.12*).
Note that `#!html` blocks have to be *self-contained*, i.e. you can't
start an HTML element in one block and close it later in a second block.
Use the following processors for achieving a similar effect.
**`#!div`**
Wrap an arbitrary Wiki content inside a &lt;div&gt; element (*since
0.11*).
**`#!span`**
Wrap an arbitrary Wiki content inside a &lt;span&gt; element (*since
0.11*).
**`#!td`**
Wrap an arbitrary Wiki content inside a &lt;td&gt; element (*since
0.12*)
**`#!th`**
Wrap an arbitrary Wiki content inside a &lt;th&gt; element (*since
0.12*)
**`#!tr`**
Can optionally be used for wrapping `#!td` and `#!th` blocks, either for
specifying row attributes of better visual grouping (*since 0.12*)
See <a href="/wiki/WikiHtml" class="wiki">WikiHtml</a> for example usage
and more details about these processors.
**Other Markups**
**`#!rst`**
Trac support for Restructured Text. See
<a href="WikiRestructuredText.html" class="wiki">WikiRestructuredText</a>.
**`#!textile`**
Supported if
<a href="http://cheeseshop.python.org/pypi/textile" class="ext-link"><span class="icon">​</span>Textile</a>
is installed. See
<a href="http://www.textism.com/tools/textile/" class="ext-link"><span class="icon">​</span>a Textile reference</a>.
**Code Highlighting Support**
**`#!c`**\
**`#!cpp`** (C++)\
**`#!python`**\
**`#!perl`**\
**`#!ruby`**\
**`#!php`**\
**`#!asp`**\
**`#!java`**\
**`#!js`** (Javascript)\
**`#!sql`**\
**`#!xml`** (XML or HTML)\
**`#!sh`** (Bourne/Bash shell)\
**etc.**\
Trac includes processors to provide inline syntax highlighting for
source code in various languages.\
\
Trac relies on external software packages for syntax coloring, like
<a href="http://pygments.org" class="ext-link"><span class="icon">​</span>Pygments</a>.\
\
See
<a href="/wiki/TracSyntaxColoring" class="wiki">TracSyntaxColoring</a>
for information about which languages are supported and how to enable
support for more languages.
Using the MIME type as processor, it is possible to syntax-highlight the
same languages that are supported when browsing source code.

**MIME Type Processors**
Some examples:

``` {.wiki}
{{{
#!text/html
<h1>text</h1>
}}}
```

The result will be syntax highlighted HTML code:

<div class="code">

    <h1>text</h1>

</div>

The same is valid for all other
<a href="/wiki/TracSyntaxColoring#SyntaxColoringSupport" class="wiki">mime types supported</a>.

``` {.wiki}
{{{
#!diff
--- Version 55
+++ Version 56
@@ -115,8 +115,9 @@
     name='TracHelloWorld', version='1.0',
     packages=find_packages(exclude=['*.tests*']),
-    entry_points = """
-        [trac.plugins]
-        helloworld = myplugs.helloworld
-    """,
+    entry_points = {
+        'trac.plugins': [
+            'helloworld = myplugs.helloworld',
+        ],
+    },
 )
}}}
```

**`#!diff`** has a particularly nice renderer:

<div class="diff" xmlns="http://www.w3.org/1999/xhtml">

-   [Version]{}
    -----------

    ** 

    115

    115

    [    name='TracHelloWorld', version='1.0',]{} 

    116

    116

    [    packages=find\_packages(exclude=\['\*.tests\*'\]),]{} 

    117

     

    [    entry\_points = """]{} 

    118

     

    [        \[trac.plugins\]]{} 

    119

     

    [        helloworld = myplugs.helloworld]{} 

    120

     

    [    """,]{} 

     

    117

    [    entry\_points = {]{} 

     

    118

    [        'trac.plugins': \[]{} 

     

    119

    [            'helloworld = myplugs.helloworld',]{} 

     

    120

    [        \],]{} 

     

    121

    [    },]{} 

    121

    122

    [)]{} 

</div>

For more processor macros developed and/or contributed by users, visit:

-   <a href="http://trac.edgewall.org/intertrac/ProcessorBazaar" class="ext-link" title="ProcessorBazaar in Trac project trac"><span class="icon">​</span>ProcessorBazaar</a>
-   <a href="http://trac.edgewall.org/intertrac/MacroBazaar" class="ext-link" title="MacroBazaar in Trac project trac"><span class="icon">​</span>MacroBazaar</a>
-   <a href="http://trac-hacks.org" class="ext-link"><span class="icon">​</span>Trac Hacks</a>
    community site

Developing processors is no different from Wiki macros. In fact they
work the same way, only the usage syntax differs. See
<a href="WikiMacros.html#DevelopingCustomMacros" class="wiki">WikiMacros#DevelopingCustomMacros</a>
for more information.

------------------------------------------------------------------------

See also: <a href="WikiMacros.html" class="wiki">WikiMacros</a>,
<a href="/wiki/WikiHtml" class="wiki">WikiHtml</a>,
<a href="WikiRestructuredText.html" class="wiki">WikiRestructuredText</a>,
<a href="/wiki/TracSyntaxColoring" class="wiki">TracSyntaxColoring</a>,
<a href="WikiFormatting.html" class="wiki">WikiFormatting</a>,
<a href="TracGuide.html" class="wiki">TracGuide</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](/wiki/WikiProcessors?action=diff&version=6 "Version 6 von trac")
<a href="/timeline?from=2012-11-03T15%3A44%3A22Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.11.2012 15:44:22">vor 5 Jahren</a>]{}
[Zuletzt geändert am 03.11.2012 15:44:22]

</div>

</div>

</div>
