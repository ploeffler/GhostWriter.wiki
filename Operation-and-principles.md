<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](Bedienung-und-Grunds%C3%A4tze) · [English](Operation-and-principles) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/principles.html)

**Program version 0.6.0**

<a name="principles"></a><h1>Principles</h1>
<p>GhostWriter helps people organize, research and manage a book so they can focus on writing. You decide what goes into your book.</p>
<a name="what-ghostwriter-does"></a><h2>What GhostWriter does</h2>
<ul>
<li><strong>Organizes:</strong> Develop an outline of chapters and sections in conversation. You can change it later.</li>
<li><strong>Researches:</strong> Research sections and chapters with sources you can check.</li>
<li><strong>Suggests:</strong> Goals, summaries and drafts are proposals; you decide what to accept.</li>
<li><strong>Version control:</strong> Git records each state saved in your repository, so you can trace changes, compare revisions and restore earlier passages.</li>
<li><strong>Produces editions:</strong> Create a proof or an edition from approved chapters in PDF, Word and e-book formats.</li>
</ul>
<a name="version-control-with-git"></a><h2>Version control with Git</h2>
<p>GhostWriter builds on Git, the version control system used in software development. Each saved change has a unique identifier. Compare revisions, trace an edit back to its starting point, restore earlier text and develop drafts separately from accepted manuscript content. Each edition remains tied to its exact source state.</p>
<p>You own this history alongside the manuscript in your repository. GhostWriter exposes its benefits through guided saving, review and acceptance; working with the book does not require Git expertise. Drafts discussed in a chat become part of this history only when saved to the repository.</p>
<p>A shared history does not mean every client has already loaded the same state. Chat context, local copies, indexes and startup caches may lag behind GitHub. Improved cross-client state checking is <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/WORKFLOW-MODEL.md#standabgleich-zwischen-clients-geplant" hreflang="de">planned (Repository, Deutsch)</a>; automatic synchronization is not yet guaranteed.</p>
<a name="what-ghostwriter-does-not-do"></a><h2>What GhostWriter does not do</h2>
<ul>
<li><strong>Make a book at the push of a button:</strong> Your decisions, experience and voice matter.</li>
<li><strong>Approve work on your behalf:</strong> Writing a section requires your writing approval. Inclusion requires section approval, chapter approval and confirmation of the edition.</li>
<li><strong>Present invention as fact:</strong> Uncertain claims are marked for review. An unresolved marker prevents a section from entering an edition.</li>
<li><strong>Make silent changes:</strong> You see what is saved, and changes are applied after your confirmation unless you deliberately enable immediate application.</li>
<li><strong>Lock you into a provider:</strong> You choose which AI services research, write or check your work.</li>
</ul>
<a name="project-rules"></a><h2>Project rules</h2>
<p>Global AI settings in <code>ghostwriter.yml</code> apply to research, brainstorming, writing, revision and fact-checking. They must not be silently weakened:</p>
<table>
<thead>
<tr>
<th>Rule</th>
<th>Value</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td>Hallucination policy</td>
<td><code>strict</code></td>
<td>Do not invent facts; acknowledge gaps.</td>
</tr>
<tr>
<td>Sources</td>
<td><code>required</code></td>
<td>Support claims with sources actually checked.</td>
</tr>
<tr>
<td>Uncertainty</td>
<td><code>explicit</code></td>
<td>Mark uncertain passages visibly.</td>
</tr>
<tr>
<td>Creativity</td>
<td><code>balanced</code></td>
<td>Use examples and imagery without distorting facts.</td>
</tr>
<tr>
<td>Web research</td>
<td><code>research</code></td>
<td>Search actively for research tasks; say when search is unavailable.</td>
</tr>
</tbody>
</table>
<p>The book's <code>ai_providers</code> settings select services for individual tasks. See <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/PROVIDERS.en.md" hreflang="en">providers (Repository, English)</a> and <a href="Using-AI-services">using AI services</a>.</p>
<a name="images-and-visual-references"></a><h2>Images and visual references</h2>
<p>Images can be assigned to a person, place, object, chapter or section. An image can be intended for the book, serve as a reference for future image generation, or be used for both purposes.</p>
<p>Uploading an image does not activate its use as a reference. The author explicitly decides whether and how it may be used. Record its origin, creator and known usage rights. Only durably stored and expressly accepted images can reliably be used in future editions. See <a href="Images-and-references">images and visual references</a> for the separate reference workflow.</p>
<a name="workflow"></a><h2>Workflow</h2>
<p><strong>Book → chapters → sections → research and brainstorming → manuscript → section approval → chapter assembly → chapter approval → edition.</strong></p>
<ul>
<li>A section is the smallest unit for research and writing; every chapter has at least one section.</li>
<li>Chapters and sections can be added, renamed and reordered; their internal identifiers remain stable.</li>
<li>A chapter can be assembled and approved only after all its sections have been approved.</li>
<li>A repository can contain a library of books, each on its own branch.</li>
</ul>
<a name="starting-a-chat"></a><h2>Starting a chat</h2>
<p>A link to <code>START.md</code> does not automatically load its contents. With a GitHub connection, the assistant reads the file after you send the repository link. Otherwise, attach the file or copy its start prompt into the chat. A dedicated GhostWriter interface for this is planned.</p>
<a name="ai-disclosure"></a><h2>AI disclosure</h2>
<p>GhostWriter was developed with assistance from Claude (Anthropic); this acknowledgement belongs in the documentation, not automatically in your book. You decide whether and how to disclose AI assistance in your book.</p>
<p><strong>GhostWriter is intended for text-led books, not photo books or picture-led collections.</strong> One scene corresponds to one section, with at most one media item. See <a href="Planned-media-layout">media within a section</a> for the requirements and implementation status.</p>
<a name="further-reading"></a><h2>Further reading</h2>
<ul>
<li><a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/GETTING-STARTED.en.md" hreflang="en">Getting started (Repository, English)</a> · <a href="Set-up-and-start">User guide</a> · <a href="Chat-views">Chat views</a></li>
<li>Visual workflows: <a href="Book-lifecycle">Book lifecycle</a> · <a href="Writing-and-revision">Creation cycle</a> · <a href="Saving-and-merging">Saving and merging</a></li>
<li><a href="Reviewing-text">Quality assurance</a> · <a href="Images-and-references">Images and visual references</a></li>
<li><a href="Using-AI-services">AI services</a> · <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/PROVIDERS.en.md" hreflang="en">Providers (Repository, English)</a> · <a href="Chat-apps-%28English%29">Chat apps</a> · <a href="Connector-setup">Connector setup</a></li>
<li><a href="Updates-%28English%29">Updates</a> · <a href="Daily-summary">Daily report</a></li>
<li><a href="https://github.com/ploeffler/GhostWriter/blob/main/START.md" hreflang="de">Assistant instructions (Repository, Deutsch)</a> and <a href="Bedienung-und-Grunds%C3%A4tze#unterlagen" hreflang="de" lang="de">technical documentation index</a> (German)</li>
</ul>



