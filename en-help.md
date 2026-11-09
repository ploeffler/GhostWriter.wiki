<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-help) · [English](en-help) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/help.html)

**Program version 0.6.0**

<a name="help-commands-and-example-prompts"></a><h1>Help: commands and example prompts</h1>
<p><a href="de-help" hreflang="de" lang="de">Deutsch</a> · English</p>
<p>Enter <strong>Help</strong> in the chat for a short list of commands and shortcuts for the current view. Use <strong>Help changes</strong>, <strong>Help sessions</strong> or <strong>Help commands</strong> to focus on a topic. Help only reads: it does not save, merge or approve anything. The assistant must disclose when tools needed for a command are unavailable.</p>
<a name="quick-command-reference"></a><h2>Quick command reference</h2>
<table>
<thead>
<tr>
<th>You enter</th>
<th>Result</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Home</code> or <code>Library</code></td>
<td>Show books</td>
</tr>
<tr>
<td><code>Overview</code></td>
<td>Show the current book</td>
</tr>
<tr>
<td><code>Chapter 2</code> or <code>Section 2.3</code></td>
<td>Open that location</td>
</tr>
<tr>
<td><code>New book: My title</code></td>
<td>Open the new-book form</td>
</tr>
<tr>
<td><code>New chapter</code></td>
<td>Open the new-chapter form</td>
</tr>
<tr>
<td><code>Save session</code></td>
<td>Preserve conversation work in a pull request</td>
</tr>
<tr>
<td><code>Session sichern</code>, <code>Chat sichern</code>, <code>Chat speichern</code></td>
<td>German aliases for saving a session</td>
</tr>
<tr>
<td><code>Load session</code></td>
<td>Read the backup to resume work; do not merge</td>
</tr>
<tr>
<td><code>Merge session backup</code></td>
<td>Check the session package, diagnose errors, attempt safe repair, recheck and merge</td>
</tr>
<tr>
<td><code>Apply changes</code></td>
<td>Open confirmation for collected book changes; only explicit confirmation merges the displayed package</td>
</tr>
<tr>
<td><code>Characters</code> or <code>Suggest characters</code></td>
<td>Show characters or suggest them from the text</td>
</tr>
<tr>
<td><code>Images 2.3</code></td>
<td>Manage section images</td>
</tr>
<tr>
<td><code>Output</code> or <code>Cover</code></td>
<td>Open output options</td>
</tr>
<tr>
<td><code>Proof</code></td>
<td>Build a preview; no published edition</td>
</tr>
<tr>
<td><code>Edition</code></td>
<td>Open the new-edition form</td>
</tr>
<tr>
<td><code>Text only</code></td>
<td>Switch to text views</td>
</tr>
<tr>
<td><code>Simple mode</code></td>
<td>Short, plain answers</td>
</tr>
<tr>
<td><code>Extended answers on</code></td>
<td>Include technical detail</td>
</tr>
</tbody>
</table>
<a name="collect-and-merge-changes"></a><h2>Collect and merge changes</h2>
<p>A <strong>pull request</strong> (change package) groups related saved changes. Preparing a package means organizing the results, saving the relevant files and making the package available for review. A session has one saved change per changed coherent topic: research, brainstorming, decisions, drafts, planning and conversation state. Together they form one package per session, not one per message.</p>
<p><strong>Save session</strong> creates or updates this package. Saving also happens after a completed discussion of open section items. An unanswered question or pending reply prevents that automatic checkpoint; explicitly deferred items are saved. <strong>Load session</strong> reads the backup. <strong>Merge session backup</strong> checks it and merges it into the intended project version. See <a href="en-sessions">session backups</a> for scope and technical limits.</p>
<table>
<thead>
<tr>
<th>Status</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td>Prepared</td>
<td>Content collected; durable storage not yet confirmed</td>
</tr>
<tr>
<td>Saved in the repository / package saved</td>
<td>Named content successfully uploaded and confirmed; the package may still be open</td>
</tr>
<tr>
<td>Checked</td>
<td>The stated checks were performed; merging is not yet confirmed</td>
</tr>
<tr>
<td>Merged</td>
<td>The checked package was successfully included in the intended project version</td>
</tr>
<tr>
<td>Approved</td>
<td>A separate explicit decision about text, a chapter, an image or an edition</td>
</tr>
</tbody>
</table>
<p>A successful save message must follow confirmed upload and name its scope. “Section saved” does not automatically mean “conversation backed up”. A session backup saves conversation work without changing the manuscript. Merging does not grant content approval. Normal book changes may merge immediately if that option was explicitly enabled; session packages still require <strong>Merge session backup</strong>.</p>
<a name="example-prompts"></a><h2>Example prompts</h2>
<p>These are ordinary requests, not shortcuts around approvals:</p>
<ul>
<li>“Which questions remain open in section 2.3?”</li>
<li>“Research this question and include sources and uncertainties.”</li>
<li>“Let’s brainstorm three openings for section 2.3.”</li>
<li>“Show our decisions, rejected ideas and open questions.”</li>
<li>“What has been saved, and what exists only in this conversation?”</li>
<li>“Which changes does this package contain?”</li>
<li>“Incorporate this material in chapter 2: <new material="" notes="" or="">.”</new></li>
<li>“Review chapter 2 against the research. Analyze only.”</li>
</ul>
<p>In an open section, <strong>RS</strong> starts immediate research and <strong>GS</strong> starts immediate ghostwriting (writing approval required). <strong>M</strong> opens confirmation for collected changes in the book overview when changes exist. Shortcuts depend on the last displayed view; the full mapping is in <a href="https://github.com/ploeffler/GhostWriter/blob/main/templates/ui/BEFUELLUNG.md#textfassung-ohne-widgets" hreflang="de">text views and shortcuts (Repository, Deutsch)</a>. See the <a href="en-guide">user guide</a> for the full process.</p>
<a name="help-output-in-the-chat"></a><h2>Help output in the chat</h2>
<p>The assistant reads this help and the current view. For <strong>Help</strong>, show roughly eight to twelve relevant commands with brief effects and mention the topic commands, rather than reproducing this file. <strong>Help commands</strong> shows the command list; <strong>Help changes</strong> explains preparation, saving, checking and merging; <strong>Help sessions</strong> explains saving, the automatic section checkpoint, loading and merging. Give shortcuts only when the view is known. Help can appear without a selected book; do not invent a project state. The German commands remain available; respond in the selected interface language.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
