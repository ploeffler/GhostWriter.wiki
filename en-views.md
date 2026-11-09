<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-views) · [English](en-views) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/views.html)

**Program version 0.6.0**

<a name="chat-views-and-forms"></a><h1>Chat views and forms</h1>
<p>GhostWriter presents overviews and forms in the chat. You choose an action or reply briefly, and the assistant saves through the repository workflow. Depending on the chat application, the same information may be presented as text with shortcuts or as native chat elements.</p>
<p>The examples below show the German interface and a test library. Icons and colors vary by application; the screenshots retain their original German labels; English native views and explicit graphical previews are available.</p>
<a name="english-core-views-and-forms"></a><h2>English core views and forms</h2>
<p><code>render_view.py --language en</code> supports every current view and form. This includes the library, project, chapter and section views; approvals and applying changes; project settings, output options, AI services and disclosure; front/back matter, characters and images; series and omnibus; chapter research and every analysis panel; import previews; repository data and all built-in wizard choices.</p>
<p>English defaults to native text. <code>--text</code> also forces text when <code>--ui-ref &lt;reviewed-ui-commit&gt;</code> is supplied. The reviewed UI version 0.43.0 remains pinned to commit <code>9a9a2029ae6ec3abb9359023cb3943a0ff10c428</code>; all 38 graphical templates have English fixed labels and script messages. An explicit <code>--ui-ref</code> enables a graphical preview. Use a widget only in a client that actually supports it.</p>
<p>The views share their original data and approval checks. Opening them saves nothing and grants no approval. Titles, descriptions, manuscripts, quotations, IDs, action codes, file conventions and configured edition names/tags stay unchanged. Saved analysis results, book-text suggestions, free-form choice specifications, server responses and configured attribution remain original content. Imported warnings are labeled as original notices. Built-in wizard labels are translated while response values, field paths, order, recommendations and selections remain identical.</p>
<p>English field names are mapped as described in <code>START.md</code>. For an edition, use <code>Date: YYYY-MM-DD</code> and optional <code>Notes: …</code>; for other forms, use their displayed field names. <code>X</code> cancels. Commands such as <code>Apply</code>, <code>All</code>, <code>Without</code>, <code>Replace</code>, <code>Question</code>, <code>Task</code> and <code>Scene</code> have the same confirmation requirements as their German equivalents.</p>
<a name="bookshelf"></a><h2>Bookshelf</h2>
<p>For a library with multiple books, the bookshelf shows each book's progress, edition and pending changes. Open a book to see its project overview, or continue setup for a book in progress.</p>
<p><img alt="German bookshelf showing two books and their progress" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/buecherregal.png" width="640"/></p>
<a name="new-book"></a><h2>New book</h2>
<p>Enter a working title, short title and author. The form previews the branch name and warns if it is already taken.</p>
<p><img alt="German new-book form with title and author fields" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/buch-anlegen.png" width="640"/></p>
<a name="setup-choices"></a><h2>Setup choices</h2>
<p>Questions with fixed answers can appear as choice cards, with a recommendation and a way to provide your own answer. Open-ended questions such as subject, goal and outline remain a conversation.</p>
<p><img alt="German choice cards for book type and length" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/auswahl.png" width="640"/></p>
<a name="project-overview"></a><h2>Project overview</h2>
<p>The overview lists chapters, status and AI API costs. Controls open project details, chapter creation and ordering, editions, AI services and settings. A library link returns to the bookshelf when it contains multiple books.</p>
<p><img alt="German project overview with chapters, status and costs" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/projektuebersicht.png" width="640"/></p>
<a name="chapter-view"></a><h2>Chapter view</h2>
<p>The chapter view lists sections, their statuses, open review markers and costs. The chapter goal and summary appear above them, alongside chapter research.</p>
<p><img alt="German chapter view with approved sections" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/kapitelansicht.png" width="640"/></p>
<p>Other forms cover sections, chapter and section creation, ordering, approvals, applying changes, AI services, settings and editions. The templates are maintained in <a href="https://github.com/ploeffler/ghostwriter-ui">ghostwriter-ui</a>.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
