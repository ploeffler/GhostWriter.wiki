<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-connector) · [English](en-connector) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/connector.html)

**Programmversion 0.6.0**

<a name="ghostwriter-mit-github-verbinden-schritt-für-schritt"></a><h1>GhostWriter mit GitHub verbinden: Schritt für Schritt</h1>
<p>Diese Anleitung ist für alle, die mit GitHub wenig zu tun haben. Du brauchst kein Programmierwissen. Plane etwa 20 Minuten ein.</p>
<blockquote>
<p><strong>Stand:</strong> 31.10.2026. Die Menüs von GitHub, claude.ai und ChatGPT ändern sich immer wieder. Heißt ein Knopf bei dir etwas anders, such nach einem ähnlichen Wort. Punkte, die noch niemand mit GhostWriter ausprobiert hat, sind mit <strong>(noch ungetestet)</strong> markiert. Ergebnisse bitte in Issue #22 eintragen.</p>
</blockquote>
<a name="worum-geht-es"></a><h2>Worum geht es?</h2>
<p>GhostWriter speichert dein Buch auf GitHub. Damit ein Chat (claude.ai oder ChatGPT) dort <strong>speichern</strong> kann, braucht er eine eigene Erlaubnis. Die eingebauten GitHub-Verbindungen der Chat-Apps können nur <strong>lesen</strong>.</p>
<p>Du richtest deshalb einmalig drei Dinge ein:</p>
<ol>
<li><strong>Eine eigene „App“ bei GitHub.</strong> Das ist kein Programm, das du installierst, sondern eine Art Ausweis. Er sagt: „Dieser Chat darf in <strong>diesem einen</strong> Buch-Repository Dateien ändern und Pull Requests anlegen, sonst nichts.“</li>
<li><strong>Einen Connector in claude.ai.</strong> Er verbindet claude.ai mit GitHub und benutzt dafür den Ausweis aus Schritt 1.</li>
<li><strong>Optional: denselben Connector in ChatGPT.</strong></li>
</ol>
<p>Danach meldest du dich einmal an und bestätigst, und jeder neue Chat kann dein Buch lesen und Änderungen als Pull Request speichern.</p>
<p><strong>Du brauchst nur den Teil für die Chat-App, die du schon hast.</strong> Nutzt du Claude, machst du Teil 1 bis 3; nutzt du ChatGPT, Teil 1 und Teil 4. Ein neues Abo für GhostWriter ist nicht nötig. Kommt später eine zweite App dazu, machst du einfach deren Teil nach; die GitHub App aus Teil 1 verwendest du dafür weiter. Welche Dienste du nutzt, trägst du in GhostWriter im Formular <strong>KI-Dienste</strong> ein.</p>
<a name="kleine-wörterliste"></a><h3>Kleine Wörterliste</h3>
<table>
<thead>
<tr>
<th>Wort</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Repository</strong> („Repo“)</td>
<td>Der Ordner deines Buchs auf GitHub, z. B. <code>deinname/mein-buch</code>.</td>
</tr>
<tr>
<td><strong>Branch</strong></td>
<td>Eine Arbeitskopie im Repository. GhostWriter schreibt Änderungen erst in die Arbeitskopie <code>ghostwriter/…</code>.</td>
</tr>
<tr>
<td><strong>Pull Request</strong></td>
<td>Ein Vorschlag „Bitte diese Änderungen ins Buch übernehmen“. Erst wenn du in GhostWriter „Änderungen übernehmen“ bestätigst, wird er übernommen.</td>
</tr>
<tr>
<td><strong>GitHub App</strong></td>
<td>Der Ausweis aus Schritt 1, mit genau festgelegten Rechten.</td>
</tr>
<tr>
<td><strong>Client-ID</strong></td>
<td>Die „Ausweisnummer“ der App. Nicht geheim.</td>
</tr>
<tr>
<td><strong>Client-Secret</strong></td>
<td>Das „Passwort“ der App. <strong>Geheim!</strong> Nie in einen Chat, eine E-Mail oder eine Datei im Repository schreiben.</td>
</tr>
<tr>
<td><strong>Connector</strong></td>
<td>Die Verbindung zwischen Chat-App und GitHub.</td>
</tr>
<tr>
<td><strong>MCP-Server</strong></td>
<td>Der Dienst von GitHub, über den der Chat mit GitHub spricht. Adresse: <code>https://api.githubcopilot.com/mcp/</code></td>
</tr>
</tbody>
</table>
<a name="bevor-du-anfängst"></a><h2>Bevor du anfängst</h2>
<ul>
<li>[ ] Du hast ein <strong>GitHub-Konto</strong> und kannst dich anmelden.</li>
<li>[ ] Dein <strong>Buch-Repository</strong> gibt es schon, z. B. <code>deinname/mein-buch</code>. Du weißt, wie es heißt.</li>
<li>[ ] Du hast ein <strong>Konto bei claude.ai</strong> (jeder Tarif; im kostenlosen Tarif ist ein eigener Connector erlaubt). Auf Team- oder Enterprise-Tarifen darf nur ein <strong>Owner</strong> der Organisation eigene Connectors hinzufügen.</li>
<li>[ ] Optional: ein <strong>ChatGPT-Konto</strong> mit Plus, Pro, Business, Enterprise oder Edu. Ob ChatGPT damit auch <strong>speichern</strong> darf, hängt vom Tarif ab; siehe Teil 4.</li>
<li>[ ] Ein Notizzettel oder Textprogramm für die Client-ID (das Secret nicht dauerhaft notieren, nur kurz kopieren).</li>
</ul>
<p>Ein Copilot-Abo brauchst du nach aktuellem Stand <strong>nicht</strong>: GitHub gibt den MCP-Server für alle GitHub-Nutzer frei. Ältere Anleitungen nennen noch ein Copilot-Abo als Voraussetzung. Erscheint beim Verbinden ein Hinweis auf Copilot, trag das bitte in Issue #22 ein.</p>
<a name="teil-1-die-github-app-anlegen-ca-10-minuten"></a><h2>Teil 1: Die GitHub App anlegen (ca. 10 Minuten)</h2>
<ol>
<li>Öffne <strong>github.com</strong> und melde dich an.</li>
<li>Klick oben rechts auf dein <strong>Profilbild</strong> und dann auf <strong>Settings</strong> (Einstellungen).</li>
<li>Scroll in der linken Spalte ganz nach unten und klick auf <strong>Developer settings</strong>.</li>
<li>Klick links auf <strong>GitHub Apps</strong> und dann auf <strong>New GitHub App</strong>.
   GitHub fragt eventuell noch einmal nach deinem Passwort. Das ist normal.</li>
<li>Fülle das Formular aus. Alles, was hier nicht steht, lässt du, wie es ist.</li>
</ol>
<table>
<thead>
<tr>
<th>Feld</th>
<th>Was du einträgst</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>GitHub App name</strong></td>
<td>Ein Name, den es bei GitHub noch nicht gibt, z. B. <code>GhostWriter-deinname</code>. Ist er vergeben, häng eine Zahl an.</td>
</tr>
<tr>
<td><strong>Homepage URL</strong></td>
<td>Die Adresse deines Buch-Repositorys, z. B. <code>https://github.com/deinname/mein-buch</code></td>
</tr>
<tr>
<td><strong>Callback URL</strong></td>
<td><code>https://claude.ai/api/mcp/auth_callback</code> (genau so, ohne Leerzeichen)</td>
</tr>
<tr>
<td><strong>Expire user authorization tokens</strong></td>
<td>Haken <strong>an</strong> lassen</td>
</tr>
<tr>
<td><strong>Request user authorization (OAuth) during installation</strong></td>
<td>Haken <strong>aus</strong> lassen</td>
</tr>
<tr>
<td><strong>Enable Device Flow</strong></td>
<td>Haken <strong>aus</strong> lassen</td>
</tr>
<tr>
<td><strong>Webhook → Active</strong></td>
<td>Haken <strong>entfernen</strong>. Wir brauchen keinen Webhook.</td>
</tr>
</tbody>
</table>
<ol start="6">
<li>Scroll zu <strong>Permissions</strong> und klapp <strong>Repository permissions</strong> auf. Stell genau diese drei ein, alles andere bleibt auf <strong>No access</strong>:</li>
</ol>
<table>
<thead>
<tr>
<th>Recht</th>
<th>Einstellung</th>
<th>Wofür</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Contents</strong></td>
<td><strong>Read and write</strong></td>
<td>Buchdateien lesen und Änderungen speichern</td>
</tr>
<tr>
<td><strong>Pull requests</strong></td>
<td><strong>Read and write</strong></td>
<td>Pull Request anlegen und nach deiner Bestätigung übernehmen</td>
</tr>
<tr>
<td><strong>Metadata</strong></td>
<td><strong>Read-only</strong></td>
<td>wird automatisch gesetzt, ist Pflicht</td>
</tr>
</tbody>
</table>
<p>Bei <strong>Organization permissions</strong> und <strong>Account permissions</strong> änderst du nichts.</p>
<ol start="7">
<li>Bei <strong>Where can this GitHub App be installed?</strong> wählst du <strong>Only on this account</strong>.</li>
<li>Klick unten auf <strong>Create GitHub App</strong>.</li>
<li>Du landest auf der Seite deiner neuen App. Dort steht <strong>Client ID</strong> (eine Zeichenfolge, die mit <code>Iv</code> beginnt). Kopier sie auf deinen Notizzettel.</li>
<li>Etwas weiter unten klickst du bei <strong>Client secrets</strong> auf <strong>Generate a new client secret</strong>. GitHub zeigt das Secret <strong>nur dieses eine Mal</strong>. Lass die Seite offen, bis du es in Teil 2 eingetragen hast.</li>
</ol>
<a name="die-app-auf-dein-buch-beschränken"></a><h3>Die App auf dein Buch beschränken</h3>
<ol start="11">
<li>Klick in der linken Spalte deiner App auf <strong>Install App</strong>.</li>
<li>Klick neben deinem Konto auf <strong>Install</strong>.</li>
<li>Wähl <strong>Only select repositories</strong> und dann <strong>nur dein Buch-Repository</strong> aus.</li>
<li>Klick auf <strong>Install</strong>.</li>
</ol>
<p>Jetzt kann die App ausschließlich dein Buch-Repository sehen und ändern, keine anderen Repositories.</p>
<a name="teil-2-connector-in-claudeai-einrichten-ca-5-minuten"></a><h2>Teil 2: Connector in claude.ai einrichten (ca. 5 Minuten)</h2>
<ol>
<li>Öffne <strong>claude.ai</strong> und melde dich an.</li>
<li>Geh zu <strong>Customize → Connectors</strong> (direkt: <code>https://claude.ai/customize/connectors</code>).
   Auf Team- oder Enterprise-Tarifen macht das ein Owner unter <strong>Organization settings → Connectors → Add → Custom</strong>.</li>
<li>Klick auf <strong>Add custom connector</strong>.</li>
<li>Trag ein:</li>
</ol>
<table>
<thead>
<tr>
<th>Feld</th>
<th>Was du einträgst</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Name</strong></td>
<td><code>GhostWriter GitHub</code></td>
</tr>
<tr>
<td><strong>URL</strong> bzw. <strong>MCP server URL</strong></td>
<td><code>https://api.githubcopilot.com/mcp/</code></td>
</tr>
</tbody>
</table>
<ol start="5">
<li>Öffne <strong>Advanced settings</strong>. Je nach Ansicht heißt die Auswahl dort <strong>OAuth client</strong> → <strong>Use your own OAuth client</strong>.
   - <strong>OAuth Client ID</strong>: die Client-ID aus Teil 1, Schritt 9
   - <strong>OAuth Client Secret</strong>: das Secret aus Teil 1, Schritt 10</li>
<li>Klick auf <strong>Add</strong>.</li>
<li>Klick beim neuen Connector auf <strong>Connect</strong>. Es öffnet sich eine Seite von GitHub: „Authorize GhostWriter-deinname“. Prüf, dass dort dein Buch-Repository steht, und klick auf <strong>Authorize</strong>.</li>
<li>Du bist zurück in claude.ai. Der Connector steht jetzt auf <strong>Connected</strong>.</li>
</ol>
<p>Jetzt kannst du die GitHub-Seite mit dem Secret schließen. Das Secret brauchst du nicht mehr; wenn du es einmal brauchst, erzeugst du in der App einfach ein neues.</p>
<p><strong>Warum eine eigene App?</strong> GitHubs MCP-Server lässt Chat-Apps sich nicht automatisch anmelden. Ohne eigene Client-ID scheitert die Verbindung mit einer Meldung wie „does not support dynamic client registration“.</p>
<p><strong>(noch ungetestet):</strong> ob GitHubs MCP-Server die Anmeldung mit einer <strong>GitHub App</strong> genauso annimmt wie mit einer einfacheren <strong>OAuth App</strong>. Klappt Teil 2 nicht, siehe „Wenn etwas nicht klappt“, Punkt 4.</p>
<a name="teil-3-in-einem-chat-benutzen"></a><h2>Teil 3: In einem Chat benutzen</h2>
<ol>
<li>Öffne einen neuen Chat in claude.ai.</li>
<li>Klick auf <strong>+</strong> und dann auf <strong>Connectors</strong>. Schalte <strong>GhostWriter GitHub</strong> ein.</li>
<li>Schick den Link zu deinem Buch-Repository, z. B. <code>https://github.com/deinname/mein-buch</code>.</li>
<li>Claude zeigt die Projektübersicht. Wenn du etwas speicherst, fragt claude.ai vor jeder Schreibaktion nach, ob es das darf. Lies die Frage und erlaube sie. Klick <strong>Always allow</strong> nur, wenn du dir sicher bist.</li>
</ol>
<p>Was du erwarten solltest:
- Nach dem Speichern meldet GhostWriter „✓ … gespeichert, Commit abc1234 · noch nicht übernommen (Pull Request #NN)“.
- In der Projektübersicht erscheint der Hinweis „1 Änderung noch nicht übernommen“ mit dem Knopf <strong>Änderungen übernehmen</strong>.
- Erst wenn du dort bestätigst, steht die Änderung im Buch.</p>
<a name="teil-4-optional-in-chatgpt-einrichten"></a><h2>Teil 4: Optional in ChatGPT einrichten</h2>
<blockquote>
<p><strong>Wichtig vorab:</strong> OpenAI macht widersprüchliche Angaben dazu, welche Tarife über eigene Connectors <strong>speichern</strong> dürfen. Sicher ist es laut OpenAI-Hilfe in <strong>Business, Enterprise und Edu</strong> (dort als Beta). Bei <strong>Plus</strong> ist es unklar, bei <strong>Pro</strong> angeblich nur Lesen. Im kostenlosen Tarif geht es nicht. <strong>(noch ungetestet)</strong></p>
</blockquote>
<ol>
<li>Öffne <strong>chatgpt.com</strong> im Browser (nicht in der Handy-App).</li>
<li>Geh zu <strong>Settings → Apps → Advanced settings</strong> und schalte <strong>Developer mode</strong> ein.
   In Business-, Enterprise- oder Edu-Arbeitsbereichen muss das eventuell zuerst ein Admin erlauben.</li>
<li>Klick auf <strong>Create app</strong> (erscheint neben <strong>Advanced settings</strong>, sobald Developer mode an ist).</li>
<li>Trag ein:
   - <strong>Name</strong>: <code>GhostWriter GitHub</code>
   - <strong>MCP Server URL</strong>: <code>https://api.githubcopilot.com/mcp/</code>
   - <strong>Authentication</strong>: <strong>OAuth</strong></li>
<li>Bietet ChatGPT Felder für <strong>Client ID</strong> und <strong>Client Secret</strong> an, trag dieselben Werte wie in Teil 2 ein. (Für ein neues Secret: in deiner GitHub App <strong>Generate a new client secret</strong>.)</li>
<li>ChatGPT zeigt eine <strong>Redirect URL</strong> oder <strong>Callback URL</strong> an. Kopier sie, geh zurück zu deiner GitHub App (<strong>Settings → Developer settings → GitHub Apps → deine App → Edit</strong>), klick bei <strong>Callback URL</strong> auf <strong>Add Callback URL</strong>, füg sie ein und klick unten auf <strong>Save changes</strong>.</li>
<li>Zurück in ChatGPT: fertig anlegen und mit GitHub verbinden (<strong>Authorize</strong>).</li>
<li>In einem neuen Chat: <strong>+</strong> → <strong>Developer mode</strong> → <strong>GhostWriter GitHub</strong> auswählen, dann den Link zum Buch schicken.</li>
</ol>
<p>ChatGPT zeigt GhostWriter nicht als Formulare, sondern als Text mit Kürzeln (z. B. <code>2.4</code>, <code>M</code>, <code>OK</code>). Das ist so gewollt.</p>
<a name="wenn-etwas-nicht-klappt"></a><h2>Wenn etwas nicht klappt</h2>
<table>
<thead>
<tr>
<th>Was du siehst</th>
<th>Was du tun kannst</th>
</tr>
</thead>
<tbody>
<tr>
<td>1. „does not support dynamic client registration“ oder „Authorization failed“ gleich beim Verbinden</td>
<td>Die Client-ID fehlt oder ist falsch. Connector entfernen und neu anlegen (Teil 2), dabei unter <strong>Advanced settings</strong> Client-ID und Secret eintragen. Einstellungen lassen sich nachträglich nicht ändern, nur neu anlegen.</td>
</tr>
<tr>
<td>2. GitHub meldet „The redirect_uri is not associated with this application“</td>
<td>Die <strong>Callback URL</strong> in der GitHub App stimmt nicht. Für claude.ai muss dort genau <code>https://claude.ai/api/mcp/auth_callback</code> stehen, für ChatGPT zusätzlich die Adresse, die ChatGPT anzeigt.</td>
</tr>
<tr>
<td>3. Lesen klappt, Speichern nicht: „Resource not accessible by integration“ oder „404 Not Found“</td>
<td>Die App ist nicht in deinem Buch-Repository installiert (Teil 1, Schritte 11–14), oder <strong>Contents</strong> bzw. <strong>Pull requests</strong> stehen nicht auf <strong>Read and write</strong>. Nach einer Änderung der Rechte musst du sie unter <strong>Settings → Applications → Installed GitHub Apps → deine App</strong> noch einmal <strong>akzeptieren</strong>.</td>
</tr>
<tr>
<td>4. Mit der GitHub App klappt die Anmeldung gar nicht</td>
<td>Ersatzweg: statt einer GitHub App eine <strong>OAuth App</strong> anlegen (<strong>Developer settings → OAuth Apps → New OAuth App</strong>, gleiche Callback URL), Client-ID und Secret wie in Teil 2 eintragen. <strong>Achtung:</strong> Eine OAuth App darf auf <strong>alle</strong> deine Repositories zugreifen, nicht nur auf das Buch. Bitte in Issue #22 melden.</td>
</tr>
<tr>
<td>5. Nach einigen Stunden fragt der Chat wieder nach der Anmeldung</td>
<td>Normal: Die Anmeldung einer GitHub App läuft nach rund acht Stunden ab und wird meist automatisch erneuert. Sonst einfach erneut <strong>Connect</strong>.</td>
</tr>
<tr>
<td>6. Der Chat zeigt nur Lesen-Werkzeuge an (ChatGPT)</td>
<td>Vermutlich erlaubt dein Tarif keine Schreibaktionen. Siehe Teil 4, „Wichtig vorab“.</td>
</tr>
<tr>
<td>7. Hinweis auf ein Copilot-Abo</td>
<td>Bitte in Issue #22 melden (mit Bildschirmfoto ohne Secret).</td>
</tr>
</tbody>
</table>
<a name="sicherheit-in-einfachen-worten"></a><h2>Sicherheit in einfachen Worten</h2>
<ul>
<li>Das <strong>Secret</strong> ist ein Passwort. Schreib es nie in einen Chat, eine Datei im Repository, ein Issue oder eine E-Mail. Hast du es versehentlich geteilt: in der GitHub App unter <strong>Client secrets</strong> löschen und ein neues erzeugen, dann den Connector neu anlegen.</li>
<li>Die App darf nur in deinem Buch-Repository Dateien ändern, in keinem anderen. Technisch könnte sie dort jede Datei ändern; GhostWriter schreibt nach seinen Regeln aber nur in die Arbeitskopie <code>ghostwriter/…</code>, und ins Buch kommt eine Änderung erst, wenn du „Änderungen übernehmen“ bestätigst. Ältere Stände bleiben in der Versionsgeschichte von GitHub erhalten.</li>
<li>Die Chat-App fragt vor jeder Schreibaktion nach. Erlaube nur, was zu dem passt, was du gerade in GhostWriter gemacht hast.</li>
<li><strong>Verbindung trennen:</strong> in claude.ai unter <strong>Customize → Connectors</strong> den Connector entfernen. Zusätzlich bei GitHub unter <strong>Settings → Applications → Authorized GitHub Apps</strong> die App widerrufen (<strong>Revoke</strong>).</li>
<li><strong>Ganz aufhören:</strong> bei GitHub unter <strong>Settings → Applications → Installed GitHub Apps</strong> die App deinstallieren und unter <strong>Developer settings → GitHub Apps</strong> löschen.</li>
</ul>
<a name="quellen"></a><h2>Quellen</h2>
<ul>
<li>Anthropic: <a href="https://claude.com/docs/connectors/custom/add-unlisted.md">Add a connector that isn't in the directory</a> (Menüs in claude.ai, eigene OAuth-Client-ID)</li>
<li>Anthropic: <a href="https://claude.com/docs/connectors/building/authentication">Authentication for connectors</a> (Callback URL <code>https://claude.ai/api/mcp/auth_callback</code>)</li>
<li>OpenAI: <a href="https://developers.openai.com/api/docs/guides/developer-mode.md">ChatGPT Developer mode</a> (Menüs, Tarife, Bestätigung von Schreibaktionen)</li>
<li><a href="https://coworker.ai/blog/chatgpt-mcp">ChatGPT MCP: Setup, Plans, and Limits</a> (Stand 15.10.2026; widersprüchliche OpenAI-Angaben zu Schreibrechten je Tarif)</li>
<li><a href="https://github.com/anthropics/claude-plugins-official/issues/283">Issue „Incompatible auth server: does not support dynamic client registration“</a> (GitHubs MCP-Server verlangt eine vorab angelegte App)</li>
<li><a href="https://www.scalekit.com/blog/github-mcp-server-per-user-oauth">GitHub MCP Server: Official, Self-Hosted and Per-User OAuth</a> (Stand 14.10.2026; kein Copilot-Abo nötig, eigene App für OAuth)</li>
<li><a href="https://github.blog/ai-and-ml/generative-ai/a-practical-guide-on-how-to-use-the-github-mcp-server/">A practical guide on how to use the GitHub MCP server</a> (GitHub-Blog, 2025; nennt noch ein Copilot-Abo als Voraussetzung)</li>
<li>Anthropic: <a href="https://claude.com/docs/third-party/claude-desktop/connectors-github">Connect to GitHub</a> (GitHub App statt OAuth App möglich; Anmeldung läuft nach etwa acht Stunden ab)</li>
</ul>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
