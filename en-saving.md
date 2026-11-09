<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-saving) · [English](en-saving) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/saving.html)

**Program version 0.6.0**

<a name="saving-merging-and-approving"></a><h1>Saving, merging and approving</h1>
<p><a href="de-saving" hreflang="de" lang="de">Deutsch</a> · English</p>
<p><a href="en-guide">User guide</a> · <a href="en-lifecycle">Book lifecycle</a> · <a href="en-writing">Creation cycle</a> · <strong>Saving and merging</strong></p>
<p>A result in the chat is not yet durably saved to the repository. Two paths are available: book changes update the book's working version; a conversation backup preserves the discussion and its results separately from the manuscript. Both paths distinguish <strong>saved</strong>, <strong>merged</strong> and <strong>content approved</strong>.</p>
<p><img alt="Saving workflow with separate paths for book changes and conversation backups, their states and independent content approval" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/speichern-en.png"/></p>
<p><a href="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/speichern-en.svg">Open the scalable SVG diagram</a></p>
<a name="save-and-merge-book-changes"></a><h2>Save and merge book changes</h2>
<p>The assistant checks the current book version and required permissions, collects all related changes for one task and validates them together. Only then are they saved as one commit in the shared change package. Unchanged content does not create another commit.</p>
<p>After confirmed upload, the state is <strong>saved, not yet merged</strong>. You can view and continue working on that version; views read from the open change package. Changes reach the merged book version only after <strong>Apply changes</strong>. You confirm the current version shown to you. If it changes meanwhile, the revised package must be shown again.</p>
<p>If you deliberately enabled <strong>immediate application</strong> (<code>changes.auto_merge: true</code>), ordinary book changes are merged automatically after saving. Content approvals remain separate explicit decisions. An edition always has its own change package and requires explicit merge confirmation.</p>
<a name="back-up-and-resume-conversation-work"></a><h2>Back up and resume conversation work</h2>
<p><strong>Save session</strong> preserves accessible messages, research, brainstorming and alternatives, decisions, drafts, planning and open questions. A summary does not replace the underlying content. Each changed coherent topic gets a commit; each session gets one separate shared change package.</p>
<p>A completed section discussion also triggers this backup path: no reply is pending, and discussed items have been answered, decided or explicitly deferred. This does not complete every task for the section or grant section approval. Scheduled background backups are not guaranteed.</p>
<p>After confirmed upload, the session is <strong>backed up, not yet merged</strong>. <strong>Merge session backup</strong> authorises validation, diagnosis, a safe technical repair attempt and revalidation. The package is merged only after successful checks. Auto-merge does not apply to conversation backups. Neither manuscript nor content approvals change.</p>
<p><strong>Load session</strong> reads saved content to resume work, including from an open change package. Loading neither saves nor merges. Missing messages or attachments remain visible. See <a href="en-sessions">session backup</a> for commands, storage, privacy and practical limits.</p>
<a name="distinguish-the-states"></a><h2>Distinguish the states</h2>
<p>These terms describe storage status; they are not additional section or chapter states.</p>
<table>
<thead>
<tr>
<th>State</th>
<th>Meaning</th>
</tr>
</thead>
<tbody>
<tr>
<td>Prepared</td>
<td>In the chat or local staging buffer; not yet durably saved to the repository.</td>
</tr>
<tr>
<td>Saved / backed up, not yet merged</td>
<td>Upload is confirmed; the change package remains open.</td>
</tr>
<tr>
<td>Checks running</td>
<td>Requirements, content and current version are being checked; the merge is not confirmed yet.</td>
</tr>
<tr>
<td>Merged</td>
<td>The package is in its intended target after a confirmed merge.</td>
</tr>
<tr>
<td>Content approved</td>
<td>A separate explicit decision confirms the exact manuscript version.</td>
</tr>
<tr>
<td>Not saved / still pending / blocked</td>
<td>An operation failed or needs clarification; report the actual retained state.</td>
</tr>
</tbody>
</table>
<a name="approval-is-a-separate-decision"></a><h2>Approval is a separate decision</h2>
<p><strong>Writing permission</strong> authorises drafting; <strong>section approval</strong> confirms the exact section text; <strong>chapter approval</strong> confirms the assembled chapter. Saving, successful technical checks and merging do not grant any of them. An eligible content approval can be recorded in an open change package; the diagram does not require merging first.</p>
<a name="if-an-operation-fails"></a><h2>If an operation fails</h2>
<p>If affected files have changed meanwhile, compare versions again before writing. Do not bypass conflicts, missing permissions or unclear decisions. Before retrying a merge after a connection error, check whether the first attempt already succeeded.</p>
<p>A success message requires a confirmed result. If upload succeeded but merging failed, the content remains <strong>saved and pending</strong>. If upload is unconfirmed, do not describe the new version as durably backed up. Existing backups remain available; the assistant reports the concrete blocker and the next required step.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
