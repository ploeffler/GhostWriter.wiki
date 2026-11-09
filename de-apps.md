<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-apps) · [English](en-apps) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/apps.html)

**Programmversion 0.6.0**

<a name="chat-apps-für-ghostwriter-v05"></a><h1>Chat-Apps für GhostWriter v0.5</h1>
<p>Stand: 31.10.2026. Vorrangig unterstützt werden Claude und ChatGPT. Funktionen der Chat-Apps ändern sich laufend; vor dem Einsatz prüfen.</p>
<a name="ergebnis"></a><h2>Ergebnis</h2>
<p>Die <strong>eingebauten GitHub-Verbindungen</strong> beider Apps können nur lesen. Für Weg A braucht GhostWriter aber Schreibzugriff: Commits auf einen Arbeits-Branch, Pull Request anlegen und mergen, Tag und Release anlegen.</p>
<table>
<thead>
<tr>
<th>Fähigkeit</th>
<th>Claude: eingebaute GitHub-Integration</th>
<th>Claude mit Arbeitsumgebung (agentische Sitzung, Claude Code)</th>
<th>ChatGPT: GitHub-Connector</th>
<th>ChatGPT: Codex</th>
<th>Eigener Connector mit GitHubs MCP-Server (beide Apps)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Repository lesen</td>
<td>ja (Dateien eines Branches)</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Commit, Branch</td>
<td>nein</td>
<td>ja</td>
<td>nein</td>
<td>ja</td>
<td>laut Werkzeugliste vorgesehen, im Chat zu testen</td>
</tr>
<tr>
<td>Pull Request anlegen</td>
<td>nein</td>
<td>ja</td>
<td>nein</td>
<td>ja</td>
<td>zu testen</td>
</tr>
<tr>
<td>Pull Request mergen</td>
<td>nein</td>
<td>ja</td>
<td>nein</td>
<td>nicht belegt</td>
<td>zu testen</td>
</tr>
<tr>
<td>Tag und Release anlegen</td>
<td>nein</td>
<td>nein: in der Sitzung vom 31.10.2026 von GitHub abgelehnt („not permitted for this session type“), ebenso Branches löschen</td>
<td>nein</td>
<td>nicht belegt</td>
<td>nicht belegt</td>
</tr>
<tr>
<td>Chat-Vorlagen als Widget mit Rückmeldung in den Chat</td>
<td>ja (Inline-Widgets)</td>
<td>ja, wenn die Sitzung Widgets anbietet</td>
<td>nein, Textfassung nötig</td>
<td>nein</td>
<td>wie die jeweilige App</td>
</tr>
</tbody>
</table>
<p>Belege:
- Claude: Die GitHub-Integration synchronisiert nur Dateinamen und Inhalte eines Branches, ohne Commit-Historie und Pull Requests (<a href="https://support.claude.com/en/articles/10167454-use-the-github-integration">Anthropic-Hilfe: Use the GitHub integration</a>).
- ChatGPT: Der GitHub-Connector in Chat und Deep Research ist zum Lesen gedacht; Codex kann Branches pushen und Pull Requests öffnen (<a href="https://www.usecarly.com/blog/chatgpt-github-integration/">Übersicht vom 9.7.2026</a>). Die Hilfeseite von OpenAI (<a href="https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt">Connecting GitHub to ChatGPT</a>) war beim Abruf nicht erreichbar.
- GitHubs offizieller MCP-Server ist unter <code>https://api.githubcopilot.com/mcp/</code> erreichbar und hat Werkzeuggruppen für Repositories und Pull Requests; für Claude Desktop und Claude Code gibt es Anleitungen, für claude.ai und ChatGPT als eigener Connector ist eine eigene OAuth-App nötig (<a href="https://github.com/github/github-mcp-server">github-mcp-server</a>, <a href="https://github.com/anthropics/claude-ai-mcp/issues/98">Diskussion zu claude.ai</a>).</p>
<a name="schreibwege-für-weg-a"></a><h2>Schreibwege für Weg A</h2>
<ol>
<li><strong>Claude mit Arbeitsumgebung.</strong> Commits, Branches, Pull Requests und Merge funktionieren heute, ebenso die Widgets; Tags und Releases nicht. Abhängig von der Claude-App mit agentischen Sitzungen.</li>
<li><strong>Eigener Connector mit GitHubs MCP-Server</strong> in Claude und ChatGPT. Einmalige OAuth-Einrichtung je App; welche Schreibwerkzeuge im Chat verfügbar sind, muss praktisch getestet werden. Anleitung: <a href="de-connector">CONNECTOR-SETUP.md</a>.</li>
<li><strong>Rückfall</strong> aus <code>docs/INTEGRATION.md</code>, Betriebsart B: Der Assistent gibt geänderte Dateien vollständig aus, der Benutzer committet selbst. Funktioniert überall, aber ohne Pull-Request-Ablauf aus dem Chat.</li>
</ol>
<p>Keiner der Wege legt verlässlich Tags und Releases an. Vorschlag: Eine Auflage wird ein Pull Request, der <code>project.current_edition</code> hochzählt und die Release Notes enthält; nach dem Merge legt eine GitHub Action Tag und Release an und hängt PDF, DOCX und EPUB an (Issues #16 und #17).</p>
<p>Welcher Weg für v0.5 gilt, wird am Ende von v0.2 entschieden.</p>
<a name="automatisch-geladene-hinweise-136"></a><h2>Automatisch geladene Hinweise (#136)</h2>
<p>Jedes GhostWriter-Repository bringt drei Einstiegsdateien mit, die mit jedem Update aus dem Hauptrepository kommen:</p>
<ul>
<li><code>CLAUDE.md</code> – liest Claude von selbst, sobald das Repository in einer Sitzung mit Repository-Zugriff eingebunden ist (Claude Code, auch in claude.ai).</li>
<li><code>AGENTS.md</code> – dieselben Regeln für andere Assistenten, die diese Datei lesen.</li>
<li><code>.claude/skills/ghostwriter/SKILL.md</code> – allgemeiner Skill für den Wiedereinstieg.</li>
</ul>
<p>Dazu kommt je Repository das <strong>Assistenten-Profil</strong> <code>assistant.yml</code> mit dem daraus erzeugten persönlichen Skill <code>.claude/skills/&lt;autor&gt;-auf-&lt;repo&gt;/SKILL.md</code> (Git-Benutzer, Autor, Standard-Erzählstimme; <code>START.md</code>, „Assistenten-Profil“). Beides gehört dem Buch und wird von Updates nie überschrieben.</p>
<p><strong>Grenzen:</strong> Automatisch geladen wird das nur von Assistenten mit Zugriff auf das Repository, die diese Dateien auch lesen. In reinen Chat-Apps (ChatGPT, Gemini, Copilot, Claude ohne eingebundenes Repository) bleibt der Hinweis in <code>README.md</code> der Einstieg; der Assistent liest <code>START.md</code> und <code>assistant.yml</code> dann beim Wiedereinstieg selbst. In diese Dateien gehören keine Secrets und keine Manuskripttexte.</p>
<a name="darstellung"></a><h2>Darstellung</h2>
<ul>
<li><strong>Claude</strong> zeigt die Vorlagen als Inline-Widgets. Der Assistent gibt nur eine Ladezeile für <code>ghostwriter-ui</code> (fester Commit, über jsDelivr) und die Daten aus; das ist deutlich kürzer als die ganze Ansicht. Ein Klick schickt die festgelegte Nachricht in den Chat.</li>
<li><strong>ChatGPT</strong> zeigt diese Widgets nicht. Dort gibt der Assistent die Textfassung aus <code>templates/ui/BEFUELLUNG.md</code> aus: Markdown mit Tabellen und Symbolen, Aktionen als Kürzel (<code>2</code>, <code>2.4</code>, <code>P</code>, <code>X</code> …), die der Benutzer per Antwort wählt. Echte Formulare in ChatGPT gingen nur über eine eigene App mit MCP-Server (Apps SDK), siehe Weg B.</li>
</ul>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
