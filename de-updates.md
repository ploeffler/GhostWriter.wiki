<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-updates) · [English](en-updates) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/updates.html)

**Programmversion 0.6.0**

<a name="ghostwriter-updates"></a><h1>GhostWriter-Updates</h1>
<p>Dein Buch-Repository bekommt neue GhostWriter-Versionen automatisch aus dem Hauptrepository. Du musst dafür nichts tun; diese Seite erklärt, was dabei passiert und was du einrichten kannst.</p>
<a name="was-passiert"></a><h2>Was passiert</h2>
<p>Kennst du den Hinweis „This branch is 3 commits behind ploeffler/GhostWriter:main“ auf GitHub? Genau den räumt GhostWriter für dich auf, nur sicherer als GitHubs Knopf <em>Sync fork</em>.</p>
<p>Die Action <strong>„GhostWriter aktualisieren“</strong> (<code>.github/workflows/update.yml</code>) läuft jeden Tag um 03:23 Uhr (UTC) und lässt sich jederzeit von Hand starten. Sie prüft <strong>jeden Branch</strong> deines Repositorys: Wie viele Commits liegt er hinter seinem Gegenstück im Hauptrepository (gleichnamiger Branch, sonst <code>main</code>)? Bei einem Repository aus der Vorlage zählt sie die Commits seit dem letzten eingespielten Stand. Liegt er dahinter, spielt sie die Commits ein:</p>
<ol>
<li><strong>Branch ohne eigene Commits</strong> (reine Kopie): Programm übernehmen und den Instanz-Einstieg erzeugen. Dafür entsteht ein Update-Commit. Nur ältere Programmstände ohne Einstiegsgenerator werden noch unmittelbar nachgezogen (Fast-Forward).</li>
<li><strong>Branch mit deinem Buch:</strong> Die Commits des Hauptrepositorys werden <strong>hineingemergt</strong>. Dabei gilt das Manifest (<code>ghostwriter-manifest.yml</code>):
   - <strong>Programmdateien</strong> (<code>managed</code>: <code>START.md</code>, <code>README.md</code>, <code>CLAUDE.md</code>, <code>AGENTS.md</code>, der allgemeine Skill <code>.claude/skills/ghostwriter/</code>, <code>docs/</code>, <code>schemas/</code>, <code>scripts/</code>, <code>templates/</code>, <code>assets/</code> (Logo und App-Symbole), <code>.github/workflows/</code>, <code>workflow.yml</code>, <code>providers.yml</code> …) kommen aus dem Hauptrepository. Ausnahme: Aus der zentralen <code>START.md</code> erzeugt der Lauf anschließend den kurzen Instanz-Einstieg und die Anweisungsmodule (siehe unten).
   - <strong>Dein Buch</strong> (<code>book</code>: <code>ghostwriter.yml</code>, <code>chapters/</code>, <code>costs/</code>, <code>research/</code>, <code>approvals.yml</code>, das Assistenten-Profil <code>assistant.yml</code>; der persönliche Skill daneben unter <code>.claude/skills/</code> wird nie angefasst) bleibt genau so, wie es ist, auch wenn das Hauptrepository die Vorlagen dafür geändert hat.
   - Konflikte in anderen Dateien bricht die Action ab und meldet sie; die führst du von Hand zusammen.</li>
<li><strong>Migrationen.</strong> Jedes Buch trägt eine <strong>Datenversion</strong> (<code>data_version</code> in <code>ghostwriter.yml</code>, fehlt = 0). Ist die neue GhostWriter-Version weiter, bringt <code>scripts/migrate_project.py</code> das Buch Schritt für Schritt auf den neuen Stand (0 → 1 → 2 …, auch über mehrere Versionen hinweg). Geändert wird nur die Struktur (neue Felder mit Vorgaben, Umbenennungen, verschobene Dateien), nie Texte, Freigaben, Läufe oder Kosten. Was umgestellt wurde, steht im Commit und in <code>.ghostwriter/update.yml</code> (<code>migration</code>); die Projekteinstellungen zeigen es beim Update-Stand. Ist ein Buch neuer als das Programm, bricht die Migration ab, und nichts wird verändert.</li>
<li><strong>Prüfung.</strong> Danach laufen die Übersichtsdatei und die Projektprüfung mit der neuen Version. <strong>Schlägt die Prüfung fehl, wird nichts eingespielt.</strong> Stattdessen öffnet die Action ein Issue „GhostWriter-Update fehlgeschlagen (Branch)“ mit dem Grund. Beim nächsten erfolgreichen Lauf wird es geschlossen.</li>
<li><strong>Push mit Wiederholung:</strong> Lehnt GitHub den Push mit einem Serverfehler ab („Internal Server Error“ u. ä.), versucht die Action es bis zu dreimal mit kurzer Pause. Ist der Branch während des Laufs weitergewandert (etwa durch „Bücherregal aktualisieren“), holt sie den neuen Stand und spielt das Update für diesen Branch einmal neu ein. Erst danach gilt der Branch als fehlgeschlagen; das Issue „GhostWriter-Update fehlgeschlagen“ nennt die Meldung von GitHub.</li>
<li><strong>Ein Commit je Branch:</strong> „GhostWriter aktualisiert auf <version>“ mit der Zeile <code>GhostWriter-Aktion: update</code>. Der Stand steht in <code>.ghostwriter/update.yml</code>.</version></li>
</ol>
<p>Danach liegt kein Branch mehr hinter dem Hauptrepository, und GitHubs Hinweis „… commits behind“ verschwindet. Ein Buch wird nie auf eine <strong>ältere</strong> Programmversion zurückgesetzt. Die Zusammenfassung jedes Laufs (<em>Actions → GhostWriter aktualisieren</em>) zeigt je Branch, wie weit er zurück war und was passiert ist.</p>
<p>Neue Versionen erscheinen erst, wenn ein Versionsschritt im Hauptrepository nach <code>main</code> gemergt ist. Zwischenstände aus Entwicklungs-Branches kommen nicht in dein Buch.</p>
<a name="täglicher-bericht-als-github-benachrichtigung"></a><h2>Täglicher Bericht als GitHub-Benachrichtigung</h2>
<p>Der tägliche Update-Lauf ergänzt die Actions-Zusammenfassung und veröffentlicht den vollständigen Bericht höchstens einmal pro UTC-Tag im festen Issue „GhostWriter: täglicher Update-Bericht“. Der Empfänger wird erwähnt; GitHub übernimmt die Benachrichtigung gemäß seinen persönlichen Einstellungen. Es werden kein SMTP-Zugang und keine zusätzlichen Secrets benötigt. Empfängerwahl, Abonnieren, Pausieren und manuelles Anfordern stehen unter <a href="de-daily#tagesbericht-erhalten">Tägliche GitHub-Übersicht</a>.</p>
<a name="bibliothek-mehrere-bücher-in-einem-repository"></a><h2>Bibliothek: mehrere Bücher in einem Repository</h2>
<p>In einer Bibliothek (#36–#39) liegt auf dem Standard-Branch nur das Programm, jedes Buch auf einem eigenen Branch <code>buch/&lt;slug&gt;</code>. Die Action aktualisiert zuerst den Standard-Branch und danach jedes Buch einzeln; die Zusammenfassung zeigt eine Zeile je Buch. Welche Branches Bücher sind, entscheidet die Erkennungsregel in <code>scripts/library.py</code>: der Standard-Branch nur, wenn er Kapitel hat (Einzelbuch), jeder <code>buch/*</code>-Branch, sonst Branches mit Kapiteln. Arbeits-Branches (<code>ghostwriter/…</code>) und andere Branches werden nicht angefasst; offene Änderungen bekommen das Update mit dem nächsten „Buchänderungen übernehmen“. Ein Fehler in einem Buch hält die anderen nicht auf; für das betroffene Buch öffnet die Action ein Issue.</p>
<a name="von-v05-auf-v06"></a><h2>Von v0.5 auf v0.6</h2>
<p><strong>Ohne Zutun:</strong> Ein Repository mit einem Buch auf dem Standard-Branch (Einzelbuch) bekommt v0.6 wie jedes Update und läuft unverändert weiter. Der Standard-Branch hat Kapitel und gilt deshalb weiter als das Buch; ein Link auf das Repository zeigt wie bisher dessen Projektübersicht.</p>
<p><strong>Umwandeln in eine Bibliothek (optional):</strong> Wer mehrere Bücher in einem Repository führen möchte, startet einmal die Action <em>Actions → In Bibliothek umwandeln → Run workflow</em> auf dem Standard-Branch. Ohne Eingabe ist das ein <strong>Probelauf</strong>: Er prüft alles und zeigt, was passieren würde, ändert aber nichts. Erst mit <code>UMWANDELN</code> im Feld <em>confirm</em>:</p>
<ol>
<li>Prüfen: Der Standard-Branch hat Kapitel; im Arbeits-Branch liegen keine offenen Änderungen (sonst zuerst im Chat „Buchänderungen übernehmen“); der Name <code>buch/&lt;kurztitel&gt;</code> ist frei (anderer Kurztitel über das Feld <em>title_short</em>).</li>
<li>Das Buch bekommt den Branch <code>buch/&lt;kurztitel&gt;</code> auf genau demselben Commit, also mit seiner ganzen Historie, und wird dort geprüft (Projektprüfung).</li>
<li>Erst danach bekommt der Standard-Branch einen Commit „In Bibliothek umgewandelt“: Buchdateien (<code>chapters/</code>, <code>costs/</code>, <code>research/</code>, <code>editions/</code>, <code>approvals.yml</code>, Übersichtsdatei) entfernt, <code>ghostwriter.yml</code> wieder der Starter, <code>library.json</code> für das Bücherregal.</li>
</ol>
<p>Tags und Releases bleiben gültig; sie zeigen weiter auf ihre Commits. Neue Auflagen entstehen auf dem Buch-Branch. Im Chat öffnet der Link auf das Repository danach das Bücherregal, ein weiteres Buch kommt über „Neues Buch“ dazu.</p>
<p><strong>Rückweg:</strong> Den Commit „In Bibliothek umgewandelt“ auf dem Standard-Branch rückgängig machen (auf GitHub: Commit öffnen → <em>Revert</em>, oder <code>git revert</code>), danach den Branch <code>buch/&lt;kurztitel&gt;</code> löschen, sofern dort seitdem nichts Neues geschrieben wurde; sonst diese Änderungen vorher auf den Standard-Branch übernehmen.</p>
<p>Neue Pflichtfelder gibt es mit v0.6 nicht; die Datenversion bleibt 1 (<code>scripts/migrate_project.py</code>).</p>
<a name="hinweis-im-chat"></a><h2>Hinweis im Chat</h2>
<p>Liegt der Buch-Branch hinter dem Hauptrepository, zeigt die <strong>Projektübersicht</strong> oben einen Hinweis, etwa „GhostWriter-Update: 3 Commits hinter ploeffler/GhostWriter:main · Version 0.3.1 verfügbar“, mit dem Knopf <strong>GhostWriter aktualisieren</strong> (Textfassung: <code>U</code>). Das kommt vor, wenn seit dem letzten nächtlichen Lauf eine neue Version erschienen ist oder wenn die Action in deinem Repository noch nicht läuft. <strong>GhostWriter aktualisieren</strong> startet die Action sofort, sofern die GitHub-Verbindung des Chats das kann; sonst bekommst du den Link <em>Actions → GhostWriter aktualisieren → Run workflow</em>.</p>
<a name="erzeugter-instanz-einstieg"></a><h2>Erzeugter Instanz-Einstieg</h2>
<p>Der Update-Lauf erzeugt nach Migration und Projektprüfung eine kurze <code>START.md</code> für das Zielrepository. Die vollständige <code>START.md</code> im Hauptrepository bleibt die zentrale Quelle. Ihre Abschnitte werden vollständig in einzeln ladbare Dateien unter <code>docs/start/</code> aufgeteilt; <code>docs/start/index.md</code> erschließt die Fachanweisungen. Der Assistent soll den Einstieg intern lesen und nur die für seine Aufgabe benötigten Anweisungen nachladen.</p>
<p>Repository, aktueller Branch und Standard-Branch stammen aus dem Update-Lauf. Die Bediensprache folgt <code>interface.language</code> des Buchs, dann <code>interface_language</code> des Profils, dann Deutsch; für Englisch gibt es eine eigene Einstiegsvorlage. Ein Buch mit Kapiteln oder einer Phase nach <code>wizard</code> erhält den Wiedereinstieg; ein neuer Buchbranch bleibt im Wizard, auch wenn die Bibliothek schon eingerichtet ist. Ein vorhandenes Bibliotheksprofil oder Bücherregal kennzeichnet eine eingerichtete Bibliothek. Veränderliche Buchstände und Branch-Zuordnungen werden im Chat weiterhin live geprüft.</p>
<p>Optionale, ausdrücklich konfigurierte Instanzangaben stehen in <code>assistant.yml</code> <strong>auf dem Standard-Branch</strong>, auch für die Einstiege der Buchbranches:</p>
<pre><code class="language-yaml">startup:
  client: openwebui
  tools:
    read_start: read_start_md
    read_file: read_file
</code></pre>
<p>Erlaubte Clients: <code>openwebui</code>, <code>chatgpt</code>, <code>claude</code>, <code>text</code>. Die Werkzeugnamen müssen zu den tatsächlich installierten Werkzeugen passen. Ohne diese Angaben bleibt die Zuordnung ausdrücklich unbekannt; aus einem Update kann kein Client oder Werkzeugname abgeleitet werden. Keine Token oder anderen Secrets eintragen. Änderungen am Profil mit <code>scripts/assistant.py ... set</code> speichern, damit der persönliche Skill weiterhin passt.</p>
<p>Die Erzeugung erfolgt <strong>im selben Update-Commit</strong> wie die Programmänderungen, auch bei einem erstmaligen Update. Sie läuft bei geänderten Vorlagen, Profil- oder Projektangaben erneut. Identische Eingaben erzeugen identische Dateien ohne Zeitstempel; der nächste Lauf erkennt den Stand als aktuell. Eine defekte Vorlage oder ein Generatorfehler verhindert den Push. Im Probelauf bleibt das Ziel unverändert.</p>
<p>Die Vorlagen liegen unter <code>templates/start/</code>, der Generator unter <code>scripts/build_start.py</code>. Die erzeugten Dateien gehören zum Programm und werden nicht individuell bearbeitet. Ein veralteter Update-Läufer muss zunächst selbst aktualisiert werden; läuft die erste Übernahme noch mit dem alten Skript, erzeugt erst der nächste Update-Lauf den Instanz-Einstieg.</p>
<p>Die kurze START.md spart Kontext, garantiert aber keine einmalige Ausführung durch das Modell. Die <a href="https://github.com/ploeffler/GhostWriter/blob/main/integrations/openwebui/README.md#kontrollierter-start-pro-chat" hreflang="de">Open-WebUI-Integration (Repository, Deutsch)</a> speichert den erfolgreichen Einstieg pro Benutzer und Chat und verhindert wiederholte GitHub-Abrufe; bei fehlendem Kontext stellt sie die Anweisungen aus dem gespeicherten Stand wieder her. Andere Clients benötigen eine entsprechende eigene Zustandsverwaltung. Open-WebUI-Modellparameter, Native-Modus und die Auswahl eingebauter Werkzeuge werden durch diese Datei nicht umgeschaltet. Ein Repository-Update verteilt den Werkzeugquelltext, installiert ihn aber nicht automatisch in Open WebUI.</p>
<a name="eigenes-buch-anlegen"></a><h2>Eigenes Buch anlegen</h2>
<blockquote>
<p><strong>Das Hauptrepository <code>ploeffler/GhostWriter</code> ist öffentlich</strong> (seit 01.11.2026) und enthält nur das Programm, keine Buchinhalte (#48). Zum Lesen braucht dein Buch-Repository deshalb kein Token; <code>GHOSTWRITER_UPDATE_TOKEN</code> ist nur nötig, damit auch Workflow-Dateien aktualisiert werden (Schritt 4).</p>
</blockquote>
<p>Ein Manuskript gehört in der Regel in ein <strong>privates</strong> Repository. Das bestimmt, wie du dein Buch anlegst:</p>
<table>
<thead>
<tr>
<th>Weg</th>
<th>Buch privat?</th>
<th>Updates</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Neues Repository aus der Vorlage</strong> (<em>Use this template</em>), Sichtbarkeit <strong>Private</strong></td>
<td>ja</td>
<td>ja, automatisch; empfohlen</td>
</tr>
<tr>
<td><strong>Fork</strong> des Hauptrepositorys</td>
<td>nur wenn das Hauptrepository privat ist; ein Fork eines öffentlichen Repositorys ist immer öffentlich</td>
<td>ja, automatisch</td>
</tr>
</tbody>
</table>
<p><strong>Empfohlen: privates Repository aus der Vorlage.</strong> Es teilt keine Git-Historie mit dem Hauptrepository; die Update-Action vergleicht deshalb den Stand aus <code>.ghostwriter/update.yml</code> mit dem Hauptrepository, zählt die neuen Commits und übernimmt die Programmdateien. Dein Buch bleibt dabei genau wie bei einem Fork unangetastet.</p>
<p>Einmalig einrichten:</p>
<ol>
<li><strong>Repository anlegen:</strong> Im Hauptrepository <em>Use this template → Create a new repository</em>, Sichtbarkeit <strong>Private</strong>.</li>
<li><strong>Actions prüfen:</strong> Im neuen Repository unter <em>Actions</em> nachsehen, ob Workflows laufen dürfen. (In einem Fork sind Workflows und geplante Läufe zuerst abgeschaltet: <em>I understand my workflows, go ahead and enable them</em> bestätigen und bei <strong>GhostWriter aktualisieren</strong> <em>Enable workflow</em> klicken.)</li>
<li><strong>Zugriff aufs Hauptrepository:</strong> Ist das Hauptrepository <strong>öffentlich</strong>, ist dafür nichts nötig. Ist es <strong>privat</strong>, braucht dein Buch-Repository das Secret <code>GHOSTWRITER_UPDATE_TOKEN</code> mit Leserecht darauf: Gehört beides demselben Konto oder derselben Organisation, genügt ein Fine-grained Token; sonst geht es nur mit einem <strong>klassischen Token</strong> (Scopes <code>repo</code> und <code>workflow</code>), weil Fine-grained Tokens nicht auf private Repositorys anderer Besitzer zugreifen können.</li>
<li><strong>Workflow-Dateien:</strong> Damit auch Dateien unter <code>.github/workflows/</code> aktualisiert werden, braucht dein Buch-Repository ebenfalls <code>GHOSTWRITER_UPDATE_TOKEN</code> (Fine-grained Token für dein eigenes Repository mit <em>Contents</em> und <em>Workflows: Read and write</em>). Ohne ihn läuft alles andere, nur diese Dateien bleiben stehen; das wird gemeldet.</li>
<li><strong>Einmal von Hand starten:</strong> <em>Actions → GhostWriter aktualisieren → Run workflow</em>. Danach läuft es täglich, und die Projekteinstellungen zeigen Version und Datum.</li>
</ol>
<p><strong>Nicht „Sync fork“ verwenden.</strong> GitHubs Knopf <em>Sync fork</em> bzw. <em>Update branch</em> würde den ganzen Starter in dein Buch mergen, auch die Vorlage von <code>ghostwriter.yml</code>. Die Update-Action übernimmt nur die Programmdateien.</p>
<p>Gut zu wissen:</p>
<ul>
<li>In <strong>öffentlichen</strong> Repositorys schaltet GitHub geplante Workflows nach 60 Tagen ohne Aktivität ab; private Buch-Repositorys betrifft das nicht.</li>
<li>Ein Fork eines <strong>privaten</strong> Repositorys wird gelöscht, wenn dir der Zugriff auf das Hauptrepository entzogen wird. Auch deshalb ist ein eigenes Repository aus der Vorlage sicherer.</li>
<li>Ordner, die nur der Entwicklung dienen (<code>tests/</code>, <code>backend/</code>), werden in Büchern nicht aktualisiert und können gelöscht werden.</li>
</ul>
<a name="branch-orientierung-in-bestehenden-buch-repositorys"></a><h2>Branch-Orientierung in bestehenden Buch-Repositorys</h2>
<p><code>BUCHSTATUS.md</code> gehört zu den verwalteten GhostWriter-Dateien. Sobald die Änderung im Hauptrepository nach <code>main</code> übernommen ist, verteilt die tägliche Update-Action sie wie andere Programm- und Dokumentationsdateien auf bestehende Buch-Repositorys und deren Buch-Branches. Voraussetzung ist, dass die Update-Action im jeweiligen Repository eingerichtet und aktiviert ist; ein manueller Lauf ist jederzeit möglich (<em>Actions → GhostWriter aktualisieren → Run workflow</em>). Neue Repositorys aus der Vorlage enthalten die Datei bereits beim Anlegen.</p>
<p>Die Datei wird beim Update aus dem Hauptrepository übernommen. Individuelle Buchinhalte und persönliche Branch-Zuordnungen gehören nicht hinein: Der Assistent prüft die Branch-Liste bei jedem Wiedereinstieg live. Das Update legt keine Branches an, verschiebt keine Manuskripte und merged keine Buch- oder Arbeits-Branches.</p>
<a name="ein--und-ausschalten"></a><h2>Ein- und ausschalten</h2>
<p>In der Projektübersicht → <strong>Projekteinstellungen</strong> → <strong>Updates</strong>: „Neue GhostWriter-Versionen automatisch einspielen“. Dort siehst du auch die installierte Version und das Datum des letzten Updates. In <code>ghostwriter.yml</code>:</p>
<pre><code class="language-yaml">updates:
  auto: true    # false = keine automatischen Updates
</code></pre>
<p>Ein Update von Hand: in GitHub unter <em>Actions → GhostWriter aktualisieren → Run workflow</em>. Mit <strong>Probelauf</strong> siehst du nur, was sich ändern würde.</p>
<a name="limits-automatik-pausiert"></a><h2>Limits: Automatik pausiert</h2>
<p>Vor dem Einspielen prüft die Action <code>scripts/limits.py check --live --automation</code>: das KI-Budget des Monats (<code>limits.ai_budget_monthly</code> gegen die Backend-API-Kosten in <code>costs/</code>), die GitHub-Actions-Minuten des Repositorys (<code>limits.actions_minutes_monthly</code>, etwa 2000 im Free-Plan bei privaten Repositorys) und das API-Rate-Limit des Tokens. Ist bei einem davon <strong>weniger als 10 %</strong> übrig, läuft die tägliche Prüfung nicht weiter: Der Schritt „Updates einspielen“ wird übersprungen, und die Action legt das Issue <strong>„GhostWriter-Automatik pausiert“</strong> an (bzw. aktualisiert es) mit dem Grund. Unter <strong>20 %</strong> steht eine Vorwarnung in der Zusammenfassung des Laufs und in der Projektübersicht.</p>
<p>Weiter geht es von selbst, sobald wieder genug übrig ist – meist mit dem neuen Monat; dann schließt der nächste Lauf das Issue. Von Hand gestartete Läufe (<em>Run workflow</em>) laufen immer. Die Beträge stehen in <strong>Projekteinstellungen → Limits</strong>:</p>
<pre><code class="language-yaml">limits:
  ai_budget_monthly: 10          # € je Monat; fehlt = keine Prüfung
  actions_minutes_monthly: 2000  # fehlt = keine Prüfung
  warn_below_percent: 20
  pause_below_percent: 10
</code></pre>
<p>Kontingente bei den KI-Anbietern selbst kommen mit dem Backend (#19, #66).</p>
<a name="token-für-private-hauptrepositorys-und-workflow-dateien"></a><h2>Token für private Hauptrepositorys und Workflow-Dateien</h2>
<p>(Für ein fremdes privates Hauptrepository gilt der klassische Token aus „Eigenes Buch anlegen“, Schritt 3.)</p>
<p>Ohne weitere Einrichtung funktioniert das Update, wenn das Hauptrepository öffentlich ist bzw. dein Buch im Hauptrepository selbst liegt. Zwei Fälle brauchen ein Secret <code>GHOSTWRITER_UPDATE_TOKEN</code>:</p>
<ul>
<li><strong>Das Hauptrepository ist privat.</strong> Dann darf dein Repository es sonst nicht lesen.</li>
<li><strong>Workflow-Dateien.</strong> GitHub erlaubt Actions mit dem eingebauten Token nicht, Dateien unter <code>.github/workflows/</code> zu ändern. Ohne Secret werden diese Dateien ausgelassen; das Update meldet das, und die Projekteinstellungen zeigen einen Hinweis.</li>
</ul>
<p>So legst du es an:</p>
<ol>
<li>GitHub → <em>Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token</em>.</li>
<li><strong>Repository access:</strong> dein Buch-Repository und, falls privat, das Hauptrepository.</li>
<li><strong>Permissions:</strong> <em>Contents: Read and write</em> und <em>Workflows: Read and write</em> für dein Buch-Repository; <em>Contents: Read-only</em> für das Hauptrepository.
   Mit einem klassischen Token stattdessen die Scopes <code>repo</code> und <code>workflow</code> anhaken. Fehlt das Workflow-Recht, lehnt GitHub den Push ab („refusing to allow a Personal Access Token to create or update workflow … without <code>workflow</code> scope“); das Update meldet dann genau das. Ein bestehender Fine-grained Token lässt sich nachträglich unter <em>Edit</em> um <em>Workflows</em> erweitern, ohne ihn neu einzutragen.</li>
<li>Ablaufdatum setzen, Token erzeugen und kopieren.</li>
<li>In deinem Buch-Repository unter <em>Settings → Secrets and variables → Actions → New repository secret</em> als <code>GHOSTWRITER_UPDATE_TOKEN</code> hinterlegen.</li>
</ol>
<p>Der Token gehört wie jeder Schlüssel nie in den Chat oder in eine Datei (siehe <a href="de-services#api-schl%C3%BCssel-als-github-secret">API-Schlüssel als GitHub-Secret</a>).</p>
<a name="eigene-änderungen-an-programmdateien"></a><h2>Eigene Änderungen an Programmdateien</h2>
<p>Änderungen an Programmdateien in deinem Buch-Repository werden beim nächsten Update überschrieben. Was dein Buch betrifft, gehört in <code>ghostwriter.yml</code> (Projektdaten, Einstellungen) oder unter <code>chapters/</code>. Fehlt dir etwas in GhostWriter selbst, ist der richtige Ort das Hauptrepository.</p>
<a name="für-entwickler"></a><h2>Für Entwickler</h2>
<ul>
<li>Welche Dateien zum Programm gehören, steht in <code>ghostwriter-manifest.yml</code> (<code>managed</code>, <code>book</code>). Neue Programmordner dort eintragen.</li>
<li><code>version</code> im Manifest beim Merge eines Versionsschritts nach <code>main</code> erhöhen; Bücher mit höherer Version werden nicht aktualisiert.</li>
<li><strong>Datenstruktur ändern (#59):</strong> Wer ein Buch-Schema in <code>schemas/</code> ändert, erhöht <code>DATA_VERSION</code> in <code>scripts/migrate_project.py</code>, trägt die Migration unter <code>MIGRATIONS[&lt;neue Version&gt;]</code> ein (idempotent, nur Struktur) und schreibt den Fingerabdruck neu: <code>python scripts/migrate_project.py --fingerprint</code>. Ist die Änderung rückwärtskompatibel (nur neue, optionale Felder), genügt der neue Fingerabdruck. Die Doku-Prüfung (<code>scripts/check_docs.py</code> in <code>validate.yml</code>) schlägt sonst an. Tests: <code>tests/test_migration.py</code> migriert die Beispielbücher (Datenversion 0) und prüft, dass ein zweiter Lauf nichts ändert.</li>
<li>Liegt ein Buch als Branch im Hauptrepository (z. B. <code>test/test-book</code>), aktualisiert die Action dort nur Bücher nach der Erkennungsregel (<code>scripts/library.py</code>: <code>buch/*</code>-Branches, sonst Branches mit Kapiteln) außer <code>update.skip_branches</code> (<code>main</code>, <code>v*</code>, <code>ghostwriter/*</code> …), jeweils gegen <code>main</code>. In Forks und eigenen Repositorys prüft sie den Standard-Branch und alle Bücher (Abschnitt „Bibliothek“).</li>
<li>Ein Buch-Branch, auf dem eine Entwicklungsfassung getestet wird, bekommt sonst nachts wieder die Programmdateien von <code>main</code>. Deshalb in Entwicklungs-Branches <code>version</code> im Manifest sofort erhöhen (z. B. <code>0.4.0</code>); Bücher mit höherer Version werden nicht angefasst.</li>
<li><code>tests/</code> gehört nicht zu <code>managed</code> und wird nicht verteilt. Tests und Testbücher (<code>tests/fixtures/</code>) prüft <code>validate.yml</code> deshalb nur im Hauptrepository; in Buch-Repositorys prüft sie nur das Buch selbst.</li>
<li>Lokal testen: <code>GITHUB_REPOSITORY=owner/buch GHOSTWRITER_UPSTREAM_URL=&lt;pfad-oder-url&gt; python scripts/update_from_upstream.py --dry-run --status status.json</code>.</li>
</ul>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
