<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

Release Management
==================

<div class="wiki-toc">

#### Table of Contents

1.  [Subversion
    Repository](release_management.html#SubversionRepository)
2.  [Checklists](release_management.html#Checklists)
    1.  [Creating a new stable
        branch](release_management.html#Creatinganewstablebranch)
    2.  [Tagging a new
        release](release_management.html#Tagginganewrelease)
3.  [GIT](release_management.html#GIT)
4.  [Downloads](release_management.html#Downloads)
5.  [References](release_management.html#References)

</div>

**![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png) Work
In Progress
![/!\\](../../../../chrome/wikiextras-icons-16/exclamation.png)**

Subversion Repository
---------------------

The subversion repository of Freetz follows the recommended repository
layout by the subversion maintainers. \[1\]

``` {.wiki}
/
  trunk
  branches
  tags
```

The main development is done in the trunk. A branch could be created if
a developer wants to work on a topic without the guaranteed stability of
his checkins all the time. Also a branch is forked when a new stable
release is planned. This branch holds the future major version (e.g.
1.2).

Mainly bugfixes should be commited to this branch. But security version
bumps are allowed, too.

Later on the Releases 1.2.1, 1.2.2 and so on should be tagged from this
branch.

Tagged versions should never be modified afterwards even if they seem
nothing else like a branch from the repository view.

Checklists
----------

In the following sections you can find the TODOs before branching and
tagging.

### Creating a new stable branch

-   Before creating a new stable branch:
    -   Update CHANGELOG file
    -   Merge changes from last stable-branch (if not done already)
    -   Rename devel-section to new stable version
-   Copy branch
-   After creating the new branch:
    -   Update version in .version file
    -   Update Config.in (set VERBOSITY\_LEVEL=0 and
        SUBVERSION\_STRING=n)
    -   Remove labor firmwares (Config.in and FIRMWARES file)
    -   Add new devel-section to CHANGELOG file in trunk

### Tagging a new release

TODO

GIT
---

As the popularity of GIT is growing rapidly, we provide a GIT mirror on
<a href="https://github.com/" class="ext-link"><span class="icon">​</span>github</a>.
At the moment only the trunk is mirrored to github because of the
different repository layout it's difficult to sync all branches and
tags. The mirror can be found
<a href="https://github.com/Freetz/freetz" class="ext-link"><span class="icon">​</span>here</a>.
\[2\]

Downloads
---------

TODO

References
----------

<a href="/changeset/1" class="changeset" title="initial upload">[1]</a>
<a href="http://svn.apache.org/repos/asf/subversion/trunk/doc/user/svn-best-practices.html" class="ext-link"><span class="icon">​</span>Subversion Best Practices</a>\
<a href="/changeset/2" class="changeset" title="nomsg">[2]</a>
<a href="https://github.com/Freetz/freetz" class="ext-link"><span class="icon">​</span>Freetz Github Mirror</a>

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](release_management%3Faction=diff&version=5.html "Version 5 von er13: update git-repository URL")
<a href="/timeline?from=2016-04-09T09%3A37%3A27Z&amp;precision=second" class="timeline" title="Siehe Journal am 09.04.2016 09:37:27">vor 23 Monaten</a>]{}
[Zuletzt geändert am 09.04.2016 09:37:27]

</div>

</div>

-   Tags
-   [development](/tags/development)
-   [howtos](/tags/howtos)

</div>
