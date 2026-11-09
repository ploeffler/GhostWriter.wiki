<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-connector) · [English](en-connector) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/connector.html)

**Program version 0.6.0**

<a name="connecting-ghostwriter-to-github"></a><h1>Connecting GhostWriter to GitHub</h1>
<p>This is a translation of the setup procedure documented on 31 October 2026. <strong>The proposed GitHub App authentication and ChatGPT write path were not fully tested in GhostWriter.</strong> App menus, supported plans, OAuth requirements and permissions can change. Check the provider's current documentation before granting access. Report GhostWriter-specific results in <a href="https://github.com/ploeffler/GhostWriter/issues/22">issue #22</a>.</p>
<a name="overview"></a><h2>Overview</h2>
<p>GhostWriter keeps the book in a GitHub repository. A chat needs suitable access to save changes. Depending on the chat and connection, a built-in GitHub integration may be read-only. The procedure below describes a custom connection to GitHub's MCP server, <code>https://api.githubcopilot.com/mcp/</code>, using a GitHub App. Set up only the chat application you intend to use.</p>
<p>You need a GitHub account, an existing book repository and a chat account that supports the relevant custom connector. You will need the GitHub App's client ID and client secret. The <strong>client secret is confidential</strong>: never put it in a chat, email, issue, repository file or commit.</p>
<a name="1-create-and-install-a-github-app"></a><h2>1. Create and install a GitHub App</h2>
<ol>
<li>In GitHub, open your profile menu → <strong>Settings → Developer settings → GitHub Apps → New GitHub App</strong>.</li>
<li>Give the app a unique name and use your book repository URL as its homepage. For Claude, the historical guide specifies <code>https://claude.ai/api/mcp/auth_callback</code> as a callback URL. Add the actual callback shown by the chat application when required.</li>
<li>In the historical setup, expiring user authorization tokens remains enabled; installation-time OAuth, device flow and the webhook are disabled.</li>
<li>Under <strong>Repository permissions</strong>, set <strong>Contents</strong> and <strong>Pull requests</strong> to <strong>Read and write</strong> and <strong>Metadata</strong> to <strong>Read-only</strong>. Leave other permissions at no access. Limit installation to your account.</li>
<li>Create the app. Copy its client ID, then generate a client secret. GitHub displays the secret only once.</li>
<li>In <strong>Install App</strong>, install it on <strong>Only select repositories</strong>, choosing only the intended book repository. Review the requested access before confirming.</li>
</ol>
<p>These permissions allow the app to change files in the selected repository. Select no additional repositories unless you intend to grant access to them.</p>
<a name="2-configure-a-custom-connector-in-claude"></a><h2>2. Configure a custom connector in Claude</h2>
<p>The historical procedure uses <strong>Customize → Connectors → Add custom connector</strong>, with the MCP server URL above. Under advanced OAuth settings, enter the app's client ID and secret. Add and connect the connector, then inspect GitHub's authorization screen and authorize only the intended access. Organization plans may require an administrator to configure connectors.</p>
<p>The original guide marked GitHub App authentication through this MCP server as <strong>untested</strong>. If it fails, inspect the callback URL and provider documentation; do not assume a successful connection grants the tools needed to write.</p>
<a name="3-use-the-connection"></a><h2>3. Use the connection</h2>
<p>In a new chat, enable the connector and send the book repository link. Check that the assistant can read the correct repository and identify which write tools are available. Review any write-approval prompts. GhostWriter's normal workflow collects changes on a working branch and applies them to the book after the required confirmation, unless immediate application has been explicitly enabled.</p>
<a name="4-optional-chatgpt-setup"></a><h2>4. Optional ChatGPT setup</h2>
<p>The historical guide describes enabling developer mode under <strong>Settings → Apps → Advanced settings</strong>, creating an app with OAuth and the MCP server URL, and registering the callback URL displayed by ChatGPT in the GitHub App. It explicitly marked plan availability and write support as <strong>untested or uncertain</strong>. Current menus and availability may differ. Verify the actual connection and available actions in the session; do not assume that a successful read test proves write or merge access.</p>
<a name="troubleshooting-and-security"></a><h2>Troubleshooting and security</h2>
<ul>
<li><strong>Dynamic client registration or authorization fails:</strong> Check the configured OAuth client and current connector requirements.</li>
<li><strong>Redirect URI mismatch:</strong> The callback registered in GitHub must match the one supplied by the chat application.</li>
<li><strong>Reading works but writing fails:</strong> Check installation on the intended repository, permissions and whether changed permissions must be accepted again. Also check which tools the chat session actually exposes.</li>
<li><strong>Alternative OAuth App:</strong> The historical guide suggests this as a fallback but warns that an OAuth App can receive broader repository access than a GitHub App restricted to selected repositories. Review the actual requested access before authorizing it.</li>
<li><strong>Secret exposed:</strong> Revoke or delete it at GitHub, create a replacement and update the connection securely.</li>
<li><strong>Disconnect:</strong> Remove the connector in the chat application and revoke its authorization in GitHub. To stop using the GitHub App entirely, uninstall and delete it in GitHub settings.</li>
</ul>
<p>For the original detailed, dated procedure and its source links, see <a href="de-connector" hreflang="de" lang="de">CONNECTOR-SETUP.md</a>.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
