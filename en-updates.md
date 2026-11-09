<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-updates) · [English](en-updates) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/updates.html)

**Program version 0.6.0**

<a name="ghostwriter-updates"></a><h1>GhostWriter updates</h1>
<p>The update workflow brings program changes from the main GhostWriter repository into your book repository. This page describes the existing workflow; the <a href="de-updates" hreflang="de" lang="de">German developer guide</a> has additional technical detail.</p>
<a name="what-the-update-does"></a><h2>What the update does</h2>
<p>The <strong>GhostWriter aktualisieren</strong> workflow (<code>.github/workflows/update.yml</code>) runs daily at 03:23 UTC and can also be started manually. It checks eligible branches against the upstream repository. For a repository created from the template, it uses the recorded upstream state in <code>.ghostwriter/update.yml</code>.</p>
<p>Program files listed under <code>managed</code> in <code>ghostwriter-manifest.yml</code> are updated. Book files listed under <code>book</code>, including manuscript, approvals, costs and the assistant profile, are preserved. Conflicts in other files cause the update to stop for manual resolution. Data migrations update structure where needed; they do not rewrite manuscript text or approvals. A newer book data version than the program supports stops the migration.</p>
<p>The update is validated before it is pushed. If validation fails, the branch is not updated and a failure issue is opened. The workflow retries certain server errors and retries once when the branch advances during the run. Its summary reports what happened for each branch. Books are not downgraded to an older program version.</p>
<p>In a library, the workflow updates the default branch and then each eligible book branch. Working branches are not updated directly. A failure on one book does not stop the others. The project overview may offer <strong>Update einspielen</strong> (install update) when a newer upstream state is available.</p>
<a name="daily-report-and-github-notifications"></a><h2>Daily report and GitHub notifications</h2>
<p>The scheduled update run posts the complete report, including branch results, at most once per UTC day in a dedicated issue. It mentions the recipient; GitHub can send the comment by email according to personal notification settings. No SMTP service or extra secrets are needed. Repeated runs do not create duplicate comments. Closing the issue pauses delivery; reopening it resumes delivery.</p>
<p>Manual runs send only when explicitly requested using the report-delivery input. Dry runs never send. Recipient selection, subscriptions and language settings are described in the <a href="en-daily#receive-the-daily-report">daily report guide</a>.</p>
<a name="create-a-private-book-repository"></a><h2>Create a private book repository</h2>
<p>The main <code>ploeffler/GhostWriter</code> repository is public. For a private manuscript, the recommended route is <strong>Use this template → Create a new repository</strong>, then choose <strong>Private</strong>. A fork of a public repository is public.</p>
<ol>
<li>Create the private repository from the template and check that Actions are enabled.</li>
<li>If the upstream repository is public, no token is needed just to read it. A private upstream requires suitable read access.</li>
<li>To update workflow files under <code>.github/workflows/</code>, configure the <code>GHOSTWRITER_UPDATE_TOKEN</code> repository secret with the necessary permissions. Without it, those workflow files are skipped and reported.</li>
<li>Run <strong>Actions → GhostWriter aktualisieren → Run workflow</strong> once. Later scheduled runs check for updates automatically.</li>
</ol>
<p>Use the GhostWriter update workflow rather than GitHub's <strong>Sync fork</strong> button: the latter may merge starter book files as well as program files.</p>
<a name="convert-an-existing-single-book-into-a-library"></a><h2>Convert an existing single book into a library</h2>
<p>A single-book repository can continue working after the v0.6 update. To hold multiple books, run <strong>Actions → In Bibliothek umwandeln → Run workflow</strong> on the default branch. Without confirmation it is a dry run. Enter <code>UMWANDELN</code> in the confirmation field only when ready to convert.</p>
<p>The workflow checks for a book, pending changes and an available <code>buch/&lt;short-title&gt;</code> branch name. It creates the book branch at the existing commit, preserving history, then converts the default branch to the program and library starter. Tags and releases continue to point to their original commits.</p>
<p>To reverse the conversion, revert the conversion commit on the default branch. Delete the book branch only after ensuring that no subsequent work on that branch would be lost; otherwise transfer that work first.</p>
<a name="automatic-updates-and-limits"></a><h2>Automatic updates and limits</h2>
<p>Project settings control automatic updates. In <code>ghostwriter.yml</code>, <code>updates.auto: true</code> enables them and <code>false</code> disables them. A manual workflow run can be used to update or preview an update.</p>
<p>Scheduled updates check configured limits. By default, less than 10% remaining pauses the automatic update; less than 20% produces a warning. Once the limit recovers, a later scheduled run can resume. The settings can include a monthly AI budget, Actions minutes, warning threshold and pause threshold. Provider-side balances depend on future backend support.</p>
<a name="update-token"></a><h2>Update token</h2>
<p>When needed, create a token with the least permissions required for the relevant repositories. Updating the book repository's workflow files requires suitable <strong>Contents</strong> and <strong>Workflows</strong> write permissions; reading a private upstream requires access to it. Store the token as the <code>GHOSTWRITER_UPDATE_TOKEN</code> Actions secret in the book repository. Never paste a token into a chat or commit it to a file. See <a href="en-services#api-keys-as-github-secrets">AI services</a>.</p>
<a name="changes-to-program-files"></a><h2>Changes to program files</h2>
<p>Local changes to managed program files can be overwritten by an update. Keep book-specific settings in the book configuration and book content in the book's own files. The manifest specifies which paths are managed by the program and which belong to the book.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
