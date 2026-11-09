<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-apps) · [English](en-apps) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/apps.html)

**Program version 0.6.0**

<a name="chat-apps-for-ghostwriter-v05"></a><h1>Chat apps for GhostWriter v0.5</h1>
<p>This is a translation of the historical assessment dated 31 October 2026. App capabilities and permissions can change; verify them in your own session before relying on them.</p>
<a name="capabilities-observed"></a><h2>Capabilities observed</h2>
<p>At the time of the assessment, the built-in GitHub connections in Claude and ChatGPT were read-only. GhostWriter's chat-based operating path needs write capabilities for working branches, pull requests and releases.</p>
<table>
<thead>
<tr>
<th>Capability</th>
<th>Claude built-in integration</th>
<th>Claude with a working environment</th>
<th>ChatGPT GitHub connector</th>
<th>ChatGPT Codex</th>
<th>Custom GitHub MCP connector</th>
</tr>
</thead>
<tbody>
<tr>
<td>Read repository</td>
<td>Yes, branch files</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td>Commit and branch</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Listed by the server; test in the chat</td>
</tr>
<tr>
<td>Open a pull request</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
<td>Test in the chat</td>
</tr>
<tr>
<td>Merge a pull request</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Not established</td>
<td>Test in the chat</td>
</tr>
<tr>
<td>Create tags and releases</td>
<td>No</td>
<td>Rejected for the tested session type; branch deletion was also rejected</td>
<td>No</td>
<td>Not established</td>
<td>Not established</td>
</tr>
<tr>
<td>Inline widgets that respond in chat</td>
<td>Yes</td>
<td>If offered by the session</td>
<td>No</td>
<td>No</td>
<td>Depends on the app</td>
</tr>
</tbody>
</table>
<p>The original assessment refers to <a href="https://support.claude.com/en/articles/10167454-use-the-github-integration">Anthropic's GitHub integration help</a>, <a href="https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt">OpenAI's GitHub connection help</a> and the official <a href="https://github.com/github/github-mcp-server">GitHub MCP server</a>. These are links for checking current information, not evidence that every capability is available in a particular session.</p>
<a name="ways-to-work-with-the-repository"></a><h2>Ways to work with the repository</h2>
<ol>
<li><strong>Claude with a working environment:</strong> The tested session could create commits, branches and pull requests and merge them. Tags and releases were rejected in that session.</li>
<li><strong>A custom GitHub MCP connector:</strong> Configure it for the chat app and test the available write operations. See <a href="en-connector">connector setup</a>.</li>
<li><strong>Manual fallback:</strong> The assistant supplies changed files for the user to commit. This works without chat write access but does not provide the same pull-request workflow in the chat.</li>
</ol>
<p>The historical plan delegates creation of edition tags and releases and attachment of PDF, DOCX and EPUB files to a GitHub Action after the corresponding changes are merged.</p>
<a name="automatically-loaded-instructions"></a><h2>Automatically loaded instructions</h2>
<p>GhostWriter repositories include <code>CLAUDE.md</code>, <code>AGENTS.md</code> and the general <code>.claude/skills/ghostwriter/SKILL.md</code>; program updates maintain them. An optional <code>assistant.yml</code> profile and its generated personal skill contain repository preferences such as Git identity, author and default narrative voice. Those belong to the book and are not overwritten by program updates.</p>
<p>Automatic loading depends on the assistant having repository access and actually supporting those files. Otherwise, the assistant must read <code>START.md</code> and <code>assistant.yml</code> as appropriate. Do not put secrets or manuscript text in these instruction files.</p>
<a name="display"></a><h2>Display</h2>
<p>Claude sessions that support inline widgets can use the pinned <code>ghostwriter-ui</code> script and data. Other sessions use text or their own supported native chat elements. Do not assume an app can display a widget merely because the template exists. The English chat mode currently uses text or native chat elements; all graphical templates also have English labels for explicitly selected previews.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
