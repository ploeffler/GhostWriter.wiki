<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](Einrichten-und-loslegen) · [English](Set-up-and-start) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/guide.html)

**Program version 0.6.0**

<a name="user-guide-from-an-empty-repository-to-the-first-edition"></a><h1>User guide: from an empty repository to the first edition</h1>
<p><a href="Einrichten-und-loslegen" hreflang="de" lang="de">Deutsch</a> · English</p>
<p>This guide follows the German <a href="Einrichten-und-loslegen" hreflang="de" lang="de">Anleitung</a>. You need a GitHub account and an AI chat assistant, ideally with GitHub access and web research. You do not need to know Git. Say <code>Interface: English</code> to request English chat operation. All current views support native English output; some linked documentation remains in German.</p>
<p>Three dedicated pages provide the visual workflows:</p>
<ul>
<li><a href="Book-lifecycle">Book lifecycle</a>: from <strong>New book</strong>, through the repeated chapter circle, to a published edition.</li>
<li><a href="Writing-and-revision">Creation cycle</a>: develop a section through research, brainstorming, new input and revision.</li>
<li><a href="Saving-and-merging">Saving, merging and approving</a>: book changes, conversation backups, their states and separate confirmations.</li>
</ul>
<p><strong>For text-led books, not photo books or picture-led collections:</strong> One scene corresponds to one section, with at most one media item. See <a href="Planned-media-layout">media within a section</a> for planned positions, wrapping and size controls.</p>
<a name="1-create-a-repository"></a><h2>1. Create a repository</h2>
<ol>
<li>Open the <a href="https://github.com/ploeffler/GhostWriter">GhostWriter repository</a> and select <strong>Use this template → Create a new repository</strong>.</li>
<li>Choose a name, such as <code>my-books</code>, and select <strong>Private</strong> if the manuscript should not be public. A fork of a public repository is public.</li>
<li>Follow <a href="Updates-%28English%29#create-a-private-book-repository">Updates: create a private book repository</a> to set up updates.</li>
</ol>
<p>The repository is a library: the default branch holds the program and each book gets its own <code>buch/&lt;short-title&gt;</code> branch.</p>
<a name="2-connect-the-chat-to-github"></a><h2>2. Connect the chat to GitHub</h2>
<p>Connect your assistant to GitHub and restrict access to the intended repository. See <a href="Chat-apps-%28English%29">chat apps</a> and <a href="Connector-setup">connector setup</a>. Without a connection the assistant can provide files in the chat for you to transfer yourself.</p>
<a name="3-start-the-first-chat"></a><h2>3. Start the first chat</h2>
<p>Send the repository URL to a new chat, for example <code>https://github.com/&lt;you&gt;/my-books</code>. The assistant reads <code>START.md</code>, explains which capabilities it has and shows the bookshelf. Without GitHub access, attach <code>START.md</code> or copy its start prompt into the chat.</p>
<a name="4-create-a-book"></a><h2>4. Create a book</h2>
<p>Choose <strong>New book</strong> (<code>Neues Buch</code> in the German form) or enter <code>New book: &lt;title&gt;</code>. Enter a working title and, optionally, a short title and author. The form previews the branch name and warns if it is already in use. After creation, the book has its own branch. See <a href="Chat-views">chat views</a> for examples.</p>
<a name="5-develop-the-outline"></a><h2>5. Develop the outline</h2>
<p>The assistant asks about subject, goal, audience, book type, language and style. Fixed choices can be presented as cards; open questions remain a conversation. Together you develop chapters and sections, with goals and summaries.</p>
<p>The book structure is created only after you explicitly approve the outline. The assistant also asks whether to apply saved changes immediately in future. Book language and interface language are separate choices.</p>
<a name="6-work-on-the-book"></a><h2>6. Work on the book</h2>
<p>The project overview lists chapters, status and costs. Open a chapter to see its sections; open a section to work on it.</p>
<p>Work follows a <a href="Writing-and-revision">creation cycle</a>: introduce new ideas, requirements and material at any time, returning to research, brainstorming or revision as needed. Once its sections are approved, assemble, review and approve the chapter. Repeat this <a href="Book-lifecycle">chapter circle</a> for further chapters.</p>
<ul>
<li><strong>Research:</strong> Research a section or an entire chapter. Results and sources are proposals for your review.</li>
<li><strong>Writing:</strong> Grant writing permission before a section is drafted. Approved text is protected: explicitly revoke section approval and grant new writing permission before editing it again.</li>
<li><strong>Front and back matter:</strong> Add a dedication, foreword, prologue, epilogue, afterword, glossary or acknowledgements when needed. They are approved like sections; you write the dedication and acknowledgements yourself. Glossary entries are maintained individually and sorted alphabetically in the book.</li>
<li><strong>AI disclosure:</strong> Decide whether and how the book mentions AI assistance. A proposed statement is included only after your confirmation.</li>
<li><strong>Output:</strong> Set layout, fonts, spacing, running heads, formats, ISBN and publisher information in output settings. A proof shows the result. Cover options include spine, bleed, back-cover text and barcode; the EPUB uses the front cover.</li>
<li><strong>Save and apply:</strong> Changes are collected until you choose to apply them, unless you enabled immediate application.</li>
<li><strong>Commands:</strong> <code>Home</code>, <code>Overview</code>, <code>Chapter 3</code>, <code>Section 3.2</code>, <code>New chapter</code>, <code>Proof</code>, <code>Edition</code> and <code>Help</code> are English chat commands. German commands remain available.</li>
</ul>
<a name="save-change-packages-and-merge-them"></a><h3>Save change packages and merge them</h3>
<p>Related book changes are saved together in a change package (pull request). A confirmed upload means <strong>saved, not yet merged</strong>; <strong>Apply changes</strong> confirms the current package and merges it into the book version. Immediate application, if deliberately enabled, applies only to ordinary book changes.</p>
<p>For conversation work, use <strong>Save session</strong> (<code>Session sichern</code>): messages, research, brainstorming, decisions, drafts and open questions are backed up separately from the manuscript. A completed section discussion also triggers this backup when no reply is pending and all discussed items are resolved or explicitly deferred. This is not continuous background saving.</p>
<p><strong>Load session</strong> (<code>Session laden</code>) reads the backup to resume work. <strong>Merge session backup</strong> (<code>Session übernehmen</code>) validates the package, diagnoses failures, attempts safe technical repair, revalidates and merges only after successful checks. It is never auto-merged on save. Neither saving nor merging grants section or chapter approval. See the <a href="Saving-and-merging">saving diagram and states</a> and <a href="Conversation-backups">session backup details</a>.</p>
<a name="7-approve"></a><h2>7. Approve</h2>
<p>Approve a section when its text is ready. The confirmation warns about open review markers; unresolved markers prevent inclusion in an edition. Approve a chapter when every section is approved and the chapter has been assembled and is ready for approval. Each approval requires its own confirmation and is recorded; it can also be revoked.</p>
<a name="8-produce-a-proof"></a><h2>8. Produce a proof</h2>
<p>Use <strong>Proof</strong> (<code>Probedruck</code>) to create a PDF of the current state for review or sharing. It includes all chapters, highlights open markers and is marked as a proof. It is not an edition and does not change the book's edition number.</p>
<p>It uses the merged book version. Merge pending changes first if you want them included in the proof.</p>
<a name="9-create-the-first-edition"></a><h2>9. Create the first edition</h2>
<p>Once the desired chapters are approved, open <strong>New edition</strong> (<code>Neue Auflage</code>) and provide the name, publication date, formats and release notes. At least one chapter must be approved; included sections must also be approved and free of unresolved markers. Merge pending book changes first.</p>
<p>The assistant presents the release notes for approval and prepares a separate edition change package. You explicitly confirm its merge, even if immediate application is enabled. GitHub then builds the files and publishes the release and tag. A failed build is not a finished edition. Published editions remain unchanged; corrections go into a later edition. See the <a href="Book-lifecycle">book lifecycle</a> for the full path.</p>
<a name="10-resume-later"></a><h2>10. Resume later</h2>
<ul>
<li><strong>New chat:</strong> Send the repository URL to return to the bookshelf. A book-branch link opens its project overview; a chapter or section file link opens that location. The saved state remains in the repository.</li>
<li><strong>More books:</strong> Create them from the bookshelf.</li>
<li><strong>Profile:</strong> <code>Profil</code> stores the Git identity used for commits, default author and narrative voice. The generated personal skill can be loaded automatically by compatible assistants; see <a href="Chat-apps-%28English%29">chat apps</a>.</li>
<li><strong>Updates:</strong> Program updates are separate from book content; see <a href="Updates-%28English%29">updates</a>.</li>
<li><strong>A v0.5 single book:</strong> It can continue as a single book. To manage multiple books in one repository, the <a href="Updates-%28English%29#convert-an-existing-single-book-into-a-library">updates guide</a> describes the optional conversion.</li>
</ul>



