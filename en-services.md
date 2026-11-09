<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-services) · [English](en-services) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/services.html)

**Program version 0.6.0**

<a name="using-ai-services-with-ghostwriter"></a><h1>Using AI services with GhostWriter</h1>
<p>Choose the services you already use and assign tasks in <strong>AI services</strong> (robot icon in the project overview; <code>D</code> in the text view). You do not need a new subscription to start. See <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/PROVIDERS.en.md" hreflang="en">providers and roles (Repository, English)</a> for the dated service catalog.</p>
<p>This guide reflects the German guide dated 1 November 2026. Provider menus and capabilities can change; check the provider's current instructions before setting up a service.</p>
<a name="choose-a-route"></a><h2>Choose a route</h2>
<table>
<thead>
<tr>
<th>Service</th>
<th>Route</th>
<th>Work involved</th>
</tr>
</thead>
<tbody>
<tr>
<td>The chat you use for GhostWriter</td>
<td><a href="en-services#current-chat">Current chat</a></td>
<td>None</td>
</tr>
<tr>
<td>Another chat app or website</td>
<td><a href="en-services#another-chat-service-copy-the-task">Copy the task</a></td>
<td>Copy and paste for each task</td>
</tr>
<tr>
<td>A model running on your computer</td>
<td><a href="en-services#local-models">Local models</a></td>
<td>Copy and paste; no web research</td>
</tr>
<tr>
<td>An API-only service</td>
<td><a href="en-services#api-only-services">API-only services</a></td>
<td>Technical setup; a GitHub secret</td>
</tr>
<tr>
<td>Research source</td>
<td><a href="en-services#research-sources">Research sources</a></td>
<td>Depends on the source</td>
</tr>
<tr>
<td>Queue agent</td>
<td><a href="en-services#queue-agents">Queue agents</a></td>
<td>Setup in GitHub</td>
</tr>
</tbody>
</table>
<a name="current-chat"></a><h2>Current chat</h2>
<p>If a task uses <strong>Current chat</strong>, or inherits a default set to the current chat, the assistant performs it in the conversation. Saving the result requires GitHub write access; see <a href="en-connector">connector setup</a>.</p>
<a name="another-chat-service-copy-the-task"></a><h2>Another chat service: copy the task</h2>
<p>For example, select a second service for research in <strong>AI services</strong>. When you start research for a section, GhostWriter prepares an assignment containing the subject, rules and expected response format.</p>
<ol>
<li>Start the task in the GhostWriter chat, for example <strong>Research · Now</strong> for a section.</li>
<li>Copy the complete assignment and paste it into a new chat with the selected service. Enable web search there for research and fact-checking if available.</li>
<li>Copy the whole response back into the GhostWriter chat, identifying the service and model if known.</li>
<li>GhostWriter checks the format and sources, summarizes the result and saves it through the normal workflow.</li>
</ol>
<p>Research becomes a research run; brainstorming becomes a brainstorming run. Writing and revision produce a draft for one section that you review before saving. Fact-checking produces a report and does not automatically change the manuscript. Writing approval is required before drafting.</p>
<p>Use one assignment per section. A selected service must not be silently replaced by the current chat. Assignments can contain book material: review the other service's data handling before sharing it. Subscription chat use is not recorded as an individual GhostWriter API cost; background API calls are tracked separately when supported.</p>
<a name="local-models"></a><h2>Local models</h2>
<p>Tools such as Ollama and LM Studio run on your computer. Copy the assignment into the local tool and return its response as above. They can help with brainstorming, writing and revision, but a local model without web access cannot verify online sources; unverified research claims must be marked accordingly.</p>
<a name="api-only-services"></a><h2>API-only services</h2>
<p>Some providers offer APIs or model platforms rather than a chat. The current chat cannot directly call every such service. Never paste an API key into a chat. If the provider offers a playground, you may copy an assignment there; direct integration depends on the supported execution path. Store keys as GitHub secrets where an authorized GitHub Action needs them.</p>
<a name="api-keys-as-github-secrets"></a><h2>API keys as GitHub secrets</h2>
<p>Ordinary work in a subscribed chat does not itself require an API key. A background API action, agent or search API may need one. <strong>Do not put a key in a chat, form, file or commit.</strong> Store it as an encrypted repository secret; GhostWriter records only the secret's name.</p>
<ol>
<li>In <strong>AI services</strong>, open the service settings, choose API-key access and note the proposed secret name.</li>
<li>Create a key with the provider and, where possible, set a spending limit.</li>
<li>In GitHub, open the repository's <strong>Settings → Secrets and variables → Actions → New repository secret</strong>. Enter the exact name and the key, then add the secret. Repository administration rights are required.</li>
<li>Save the service settings. The overview update can check secret names and report whether the expected name exists; it does not read secret values. If needed, run the overview update workflow again.</li>
</ol>
<p>If a key was accidentally pasted into a chat, revoke it with the provider and create a new one. Some platforms also require a region or endpoint; record non-secret settings without including credentials. Provider-specific authentication and subscription options can change, so verify them with the provider.</p>
<a name="research-sources"></a><h2>Research sources</h2>
<p>Literature catalogs such as Semantic Scholar and OpenAlex can be named in a research assignment for a web-enabled service to search. Search APIs requiring keys need a supported integration; they can be configured for later use. Sources supplement the research service rather than writing the book themselves.</p>
<a name="queue-agents"></a><h2>Queue agents</h2>
<p>The task queue uses GitHub issues. An agent may work on an issue and propose a pull request; the default is manual processing in chat. Configure an agent in <strong>AI services</strong> and follow its provider's GitHub setup. An agent running in Actions may need an API-key secret. Approvals remain with you: completing an issue or an agent's work is not a book approval.</p>
<a name="add-or-remove-a-service-later"></a><h2>Add or remove a service later</h2>
<p>Open <strong>AI services</strong> from the project overview, expand the list of additional services and select the one you use. Configure access method, optional model, GitHub connection, plan, monthly subscription cost and non-secret notes. Assign its tasks and save. The change follows the normal apply-changes workflow. To stop using a service, deselect it and save; its tasks revert to the default.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
