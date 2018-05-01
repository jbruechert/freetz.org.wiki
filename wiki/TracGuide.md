<div id="content" class="wiki">

<div class="wikipage searchable">

<div id="wikipage" class="trac-content">

The Trac User and Administration Guide
======================================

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

[*The <a href="TracGuide.html" class="wiki">TracGuide</a> is meant to
serve as a starting point for all documentation regarding Trac usage and
development. The guide is a free document, a collaborative effort, and a
part of the
<a href="http://trac.edgewall.org" class="ext-link"><span class="icon">​</span>Trac Project</a>
itself.*]
Introduction
------------

Trac is an enhanced wiki and issue tracking system for software
development projects. Trac uses a minimalistic approach to web-based
software project management. It strives to help developers write great
software while staying out of the way. Trac should impose as little as
possible on a team's established development process and policies.

It provides an interface to Subversion (and other version control
systems), an integrated Wiki and convenient reporting facilities.

Trac allows wiki markup in issue descriptions and commit messages,
creating links and seamless references between bugs, tasks, changesets,
files and wiki pages. A timeline shows all current and past project
events in order, making the acquisition of an overview of the project
and tracking progress very easy. The roadmap shows the road ahead,
listing the upcoming milestones.

User Guide
----------

-   Using the Wiki subsystem
    -   <a href="/wiki/TracWiki" class="wiki">TracWiki</a> — How to use
        the built-in Wiki.
    -   <a href="WikiFormatting.html" class="wiki">WikiFormatting</a> —
        Reference to the wiki syntax used throughout.
-   Using the Version Control subsystem
    -   <a href="/wiki/TracBrowser" class="wiki">TracBrowser</a> —
        Browsing source code with Trac.
    -   <a href="/wiki/TracChangeset" class="wiki">TracChangeset</a> —
        Viewing changes to source code.
    -   <a href="/wiki/TracRevisionLog" class="wiki">TracRevisionLog</a>
        — Viewing change history.
-   Using the Ticket subsystem
    -   <a href="/wiki/TracTickets" class="wiki">TracTickets</a> — Using
        the issue tracker.
    -   <a href="/wiki/TracRoadmap" class="wiki">TracRoadmap</a> — The
        roadmap helps tracking project progress.
    -   <a href="/wiki/TracReports" class="wiki">TracReports</a> —
        Writing and using reports.
    -   <a href="/wiki/TracQuery" class="wiki">TracQuery</a> — Executing
        custom ticket queries.
    -   <a href="/wiki/TracBatchModify" class="wiki">TracBatchModify</a> -
        Modifying a batch of tickets in one request.
-   Other modules and general topics
    -   <a href="/wiki/TracSearch" class="wiki">TracSearch</a> — Full
        text search in all content.
    -   <a href="/wiki/TracTimeline" class="wiki">TracTimeline</a> — The
        timeline provides a historic perspective on a project.
    -   <a href="/wiki/TracRss" class="wiki">TracRss</a> — RSS content
        syndication in Trac.
    -   <a href="/wiki/TracAccessibility" class="wiki">TracAccessibility</a>
        — Accessibility keys support

Administrator Guide
-------------------

-   Installation and upgrade
    -   <a href="/wiki/TracInstall" class="wiki">TracInstall</a> — How
        to install and run Trac.
    -   <a href="/wiki/TracUpgrade" class="wiki">TracUpgrade</a> — How
        to upgrade existing installations.
    -   <a href="/wiki/TracImport" class="wiki">TracImport</a> —
        Importing tickets from other bug databases.
    -   <a href="/wiki/TracPlugins" class="wiki">TracPlugins</a> —
        Installing and managing Trac extensions.
-   Configuration and customization
    -   <a href="/wiki/TracIni" class="wiki">TracIni</a> — Trac
        configuration file reference.
    -   <a href="/wiki/TracPermissions" class="wiki">TracPermissions</a>
        — Access control and permissions.
    -   <a href="/wiki/TracNavigation" class="wiki">TracNavigation</a> —
        Customize main navigation menus.
    -   <a href="/wiki/TracInterfaceCustomization" class="wiki">TracInterfaceCustomization</a>
        — Customizing the Trac interface.
    -   <a href="/wiki/TracLogging" class="wiki">TracLogging</a> — The
        Trac logging facility.
-   Administering the Version Control subsystem
    -   <a href="/wiki/TracRepositoryAdmin" class="wiki">TracRepositoryAdmin</a>
        — Management of Source Code Repositories.
-   Administering the Ticket subsystem
    -   <a href="/wiki/TracTicketsCustomFields" class="wiki">TracTicketsCustomFields</a>
        — Expanding tickets with customized fields.
    -   <a href="/wiki/TracNotification" class="wiki">TracNotification</a>
        — Email notification.
    -   <a href="/wiki/TracWorkflow" class="wiki">TracWorkflow</a> —
        Configurable Ticket Workflow.
-   Reference
    -   <a href="/wiki/TracEnvironment" class="wiki">TracEnvironment</a>
        — All you need to know about Trac environments
    -   <a href="/wiki/TracAdmin" class="wiki">TracAdmin</a> —
        Administering a Trac project via the command-line.

Support and Other Sources of Information
----------------------------------------

-   <a href="http://trac.edgewall.org/intertrac/TracFaq" class="ext-link" title="TracFaq in Trac project trac"><span class="icon">​</span>Trac FAQ</a>
    — A collection of Frequently Asked Questions (on the project
    website).
-   <a href="http://trac.edgewall.org/intertrac/TracDev" class="ext-link" title="TracDev in Trac project trac"><span class="icon">​</span>TracDev</a>
    and
    <a href="http://trac.edgewall.org/intertrac/TracDev/ApiDocs" class="ext-link" title="TracDev/ApiDocs in Trac project trac"><span class="icon">​</span>API docs</a>
    — Trac Developer documentation
-   <a href="/wiki/TracSupport" class="wiki">TracSupport</a> — How to
    get more information

If you are looking for a good place to ask a question about Trac, look
no further than the
<a href="http://trac.edgewall.org/wiki/MailingList" class="ext-link"><span class="icon">​</span>MailingList</a>.
It provides a friendly environment to discuss openly among Trac users
and developers.

</div>

<div class="trac-modifiedby">

[[zuletzt
geändert](/wiki/TracGuide?action=diff&version=4 "Version 4 von trac")
<a href="/timeline?from=2012-11-03T15%3A44%3A22Z&amp;precision=second" class="timeline" title="Siehe Journal am 03.11.2012 15:44:22">vor 5 Jahren</a>]{}
[Zuletzt geändert am 03.11.2012 15:44:22]

</div>

</div>

</div>
