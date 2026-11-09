<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-daily) · [English](en-daily) · [Website with search](https://ploeffler.github.io/GhostWriter/documentation/en/daily.html)

**Program version 0.6.0**

<a name="daily-github-report"></a><h1>Daily GitHub report</h1>
<p><a href="de-daily" hreflang="de" lang="de">Deutsch</a> · English</p>
<p>The existing <strong>GhostWriter aktualisieren</strong> (Update GhostWriter) workflow adds a report covering the last 24 hours to its Actions summary. The scheduled run also delivers at most one complete report per UTC day as a comment in a dedicated issue. No SMTP service or additional secrets are needed.</p>
<a name="book-content"></a><h2>Book content</h2>
<p>For each recognised book branch, the report counts content commits and distinct changed content files under <code>chapters/</code>, <code>matter/</code>, <code>cover/</code>, <code>characters/</code>, <code>story/</code> and <code>research/</code>, provided those paths are listed as book content in the manifest.</p>
<p>Program files, update metadata, configuration changes and changes limited to status or approvals do not count. Administrative fields in section frontmatter, status columns in chapter overviews and the chapter status section are excluded before comparison. Changes to manuscript text, paragraph breaks and substantive overview information still count. Books without content changes are omitted. Missing branch data is reported as unknown.</p>
<a name="pull-requests-and-decisions"></a><h2>Pull requests and decisions</h2>
<p>The report lists pull requests updated during the last 24 hours in the main repository specified by <code>upstream.repo</code>. It also lists older open pull requests with pending reviews, requested changes, merge conflicts or checks needing attention. Unknown states remain unknown. A merge decision never grants approval automatically.</p>
<p>Titles, branch names and user content are preserved in their original language.</p>
<a name="update-status"></a><h2>Update status</h2>
<p>The report shows the current update step result and any limit pause. A manual run that proceeds despite a pause is marked with a warning. Open update-failure or pause issues and failed or cancelled update runs from the last 24 hours are linked from the current book repository. Missing API data is explicitly marked as unavailable.</p>
<a name="receive-the-daily-report"></a><h2>Receive the daily report</h2>
<p>The first delivery creates <strong>GhostWriter: daily update report</strong> in the current repository. Each daily comment contains both the branch update results and the daily report, mentions the recipient and links to the workflow run. Existing report issues are identified by a stable hidden marker, so changing the interface language or issue title does not create another issue.</p>
<p>The recipient defaults to the scheduled workflow's GitHub actor (<code>github.actor</code>). Set the repository variable <code>GHOSTWRITER_REPORT_RECIPIENT</code> to a GitHub username to use a fixed recipient. For an organisation-owned repository, choose a user rather than the organisation name.</p>
<p>The recipient enables email notifications for mentions or subscribed conversations in their personal GitHub settings and can <strong>Subscribe</strong> to the report issue. GitHub handles delivery according to those settings; GhostWriter cannot force email when notifications are disabled. Other subscribers may also receive notifications. The initial issue creation may cause an additional notification to repository watchers.</p>
<p>Repeated runs on the same UTC day do not add or edit a comment. The existing workflow concurrency lock prevents parallel deliveries. Closing the report issue pauses delivery; reopening it resumes delivery. Preserve the hidden marker in the issue body.</p>
<p>Manual update runs do not send a report by default. Select <strong>Vollständigen Tagesbericht als Issue-Kommentar zustellen</strong> (Deliver the complete daily report as an issue comment) to request delivery manually. The daily limit still applies. Dry runs never deliver a report.</p>
<p>Delivery failures do not affect the update result and appear in the Actions summary. Reports exceeding GitHub's comment size limit remain available in the Actions summary; they are neither truncated nor split into multiple comments. The workflow uses its existing <code>issues: write</code> permission.</p>
<p>For fewer emails, restrict normal Actions notifications to failures and reduce other unwanted repository subscriptions. GhostWriter does not change personal GitHub settings.</p>
<a name="report-language"></a><h2>Report language</h2>
<p>The report supports German and English. Set the repository variable <code>GHOSTWRITER_INTERFACE_LANGUAGE</code> to <code>en</code> for scheduled runs. Without this override, the optional book setting <code>interface.language</code> takes precedence over <code>assistant.yml: interface_language</code> from the default branch; the fallback is German. The manuscript language (<code>project.language</code>) does not select the interface language. Language variants such as <code>en-GB</code> use their supported base language; unsupported languages fall back to German.</p>
<p>For a local preview, use <code>python scripts/daily_summary.py --language en</code>. A preview does not send comments unless delivery is explicitly enabled by its workflow environment.</p>
<p>This first localisation step covers daily report headings, labels, decisions and delivery messages. Original branch update details and limit descriptions are still produced by the existing update and limit scripts and may remain German. Graphical templates and generated chat views will be migrated separately; this is not yet a fully translated interface.</p>
<hr/>



---

Developed with support from Claude (Anthropic)<br>
Developed with support from Codex (OpenAI)
