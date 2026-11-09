<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-troubleshooting) · [English](en-troubleshooting) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/troubleshooting.html)

**Program version 0.6.0**

<a name="troubleshooting"></a><h1>Troubleshooting</h1>
<p><a href="de-troubleshooting" hreflang="de" lang="de">Deutsch</a> · English</p>
<a name="the-assistant-cannot-read-the-repository"></a><h2>The assistant cannot read the repository</h2>
<p>Check your chat app’s GitHub connection and access to the correct repository. A link alone does not load files. Without a connection, attach START.md and transfer files yourself. See <a href="en-apps">chat apps</a> and <a href="en-connector">connector setup</a>. Never share access keys in the chat.</p>
<a name="the-view-does-not-appear-or-cannot-be-used"></a><h2>The view does not appear or cannot be used</h2>
<p>Enter <strong>Text only</strong>. ChatGPT and other clients can use native text views; widget support varies. Use <strong>Overview</strong>, <strong>Chapter 2</strong> or <strong>Section 2.3</strong> to open the relevant place. <a href="en-help">Help</a> explains more commands.</p>
<a name="my-change-is-missing"></a><h2>My change is missing</h2>
<p>Ask: “What has been saved, and what exists only in this conversation?” An open pull request is saved but has not been merged. <strong>Load session</strong> reads conversation backups; <strong>Merge session backup</strong> checks and merges that backup’s pull request. Book changes have their own merge step. See <a href="en-saving">saving</a> and <a href="en-sessions">conversation backups</a>.</p>
<a name="saving-reports-a-newer-version-or-an-error"></a><h2>Saving reports a newer version or an error</h2>
<p>Do not blindly overwrite or retry. Ask the assistant to read the current version, compare the differences and reconcile the intended change. A success message requires confirmed storage. The assistant must disclose missing tools or permissions.</p>
<a name="writing-or-an-edition-is-blocked"></a><h2>Writing or an edition is blocked</h2>
<p>Writing requires writing approval. Approved text must have its approval explicitly revoked and writing approved again before changes. An edition requires the relevant chapter and section approvals and resolved open markers. Ask for the specific blocker; request a <strong>Proof</strong> for reading. See the <a href="en-guide">user guide</a>.</p>
<a name="an-image-does-not-use-my-reference"></a><h2>An image does not use my reference</h2>
<p>Storing a reference does not confirm that it was passed to an image service. The assistant must separately attach selected files to a service that supports references, or disclose the limitation. See <a href="en-images">images and references</a>.</p>
<a name="the-problem-persists"></a><h2>The problem persists</h2>
<p>Record the command, error, client and program version (<strong>Data</strong>). Report program errors in the main repository without exposing private book text, chats or keys. Search for an existing report first. See <a href="en-updates">updates</a> for update status.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
