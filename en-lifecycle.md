<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-lifecycle) · [English](en-lifecycle) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/lifecycle.html)

**Program version 0.6.0**

<a name="book-lifecycle-from-a-new-book-to-a-published-edition"></a><h1>Book lifecycle: from a new book to a published edition</h1>
<p><a href="de-lifecycle" hreflang="de" lang="de">Deutsch</a> · English</p>
<p><a href="en-guide">User guide</a> · <strong>Book lifecycle</strong> · <a href="en-writing">Creation cycle</a> · <a href="en-saving">Saving and merging</a></p>
<p>Set up the book once. Then repeat the chapter cycle: create its sections, assemble and review the chapter, and approve it. When you explicitly request an edition, the desired approved book version becomes a published release.</p>
<p><img alt="Book lifecycle with a circular chapter workflow, from book creation to a published edition" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/buchkreislauf-en.png"/></p>
<p><a href="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/buchkreislauf-en.svg">Open the scalable SVG diagram</a></p>
<a name="set-up-once"></a><h2>Set up once</h2>
<p><strong>New book</strong> creates a separate book branch. The working title, optional short title and author are saved; the book is <strong>being set up</strong>. Discuss its topic, goal, audience, style, chapters and sections. Further book files are created only after you explicitly approve the complete structure. A separate <a href="en-sessions">conversation backup</a> remains possible.</p>
<p>After structure approval, the outline is saved and merged as a shared change package. Chapters and sections begin as <strong>planned</strong> (<code>planned</code>). Saving, merging and approving content are <a href="en-saving">separate decisions</a>.</p>
<a name="repeat-the-chapter-cycle"></a><h2>Repeat the chapter cycle</h2>
<ol>
<li><strong>Create the sections:</strong> The chapter is <strong>in progress</strong> (<code>in_progress</code>). Follow the separate <a href="en-writing">creation cycle</a> for each section, repeating it as needed. Its details are not repeated here.</li>
<li><strong>Assemble and review:</strong> Once all sections are approved, the chapter is <strong>ready for assembly</strong> (<code>ready_for_assembly</code>). It moves through <strong>assembly</strong> (<code>assembly</code>), <strong>review</strong> (<code>review</code>) and <strong>ready for approval</strong> (<code>ready_for_approval</code>). Review the entire chapter, including transitions and continuity.</li>
<li><strong>Explicitly approve the chapter:</strong> You confirm the assembled version; the chapter is <strong>approved</strong> (<code>approved</code>). Repeat the same circle for the next chapter. You can work on chapters in a different order from their final reading order.</li>
</ol>
<p>If chapter review reveals changes, return to the affected work. Before changing an approved section, explicitly revoke its approval and grant new writing permission. Affected chapter approvals and structural changes must also follow the <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/WORKFLOW-MODEL.md" hreflang="de">workflow rules (German) (Repository, Deutsch)</a>. Review never grants automatic approval.</p>
<a name="leave-the-chapter-circle-to-publish-an-edition"></a><h2>Leave the chapter circle to publish an edition</h2>
<p>An edition requires at least one approved chapter. Its included sections must be approved; unresolved markers, including markers in sources, block publication. Merge pending book changes first so that they are included.</p>
<p><strong>New edition</strong> checks the requirements and presents release notes for approval. The prepared edition gets its own change package. You explicitly confirm its merge, even if ordinary book changes are allowed to merge immediately. GitHub then builds the selected output files and publishes a tag and release. A running or failed build is not a finished edition.</p>
<p>A <strong>published edition</strong> remains unchanged. Collect corrections in the working version, explicitly revoking affected approvals first. A later edition needs its own preparation and confirmation.</p>
<p>An optional <strong>proof copy</strong> is a marked PDF of the merged book version, including unfinished text and unresolved markers. It neither publishes an edition nor grants approval. Merge pending changes first if you want them included in the proof.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
