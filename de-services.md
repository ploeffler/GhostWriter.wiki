<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-services) · [English](en-services) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/services.html)

**Programmversion 0.6.0**

<a name="ki-dienste-mit-ghostwriter-nutzen"></a><h1>KI-Dienste mit GhostWriter nutzen</h1>
<p>Diese Anleitung zeigt, wie du einen KI-Dienst, den du schon hast, für eine Aufgabe in GhostWriter einsetzt. Welche Dienste du hast und wer welche Aufgabe übernimmt, legst du im Formular <strong>KI-Dienste</strong> fest (Projektübersicht, Roboter-Symbol; in der Textfassung <code>D</code>).</p>
<blockquote>
<p><strong>Grundsatz:</strong> Fang mit dem an, was du schon hast. Für GhostWriter brauchst du kein neues Abo. Weitere Dienste kannst du jederzeit später ergänzen.</p>
</blockquote>
<p><strong>Stand:</strong> 01.11.2026. Menüs und Funktionen der Anbieter ändern sich oft. Diese Anleitung beschreibt deshalb den Ablauf, nicht jeden Knopf beim Anbieter.</p>
<a name="welcher-weg-passt-zu-deinem-dienst"></a><h2>Welcher Weg passt zu deinem Dienst?</h2>
<table>
<thead>
<tr>
<th>Dein Dienst</th>
<th>Weg</th>
<th>Aufwand</th>
</tr>
</thead>
<tbody>
<tr>
<td>Der Chat, in dem du mit GhostWriter arbeitest</td>
<td><a href="de-services#weg-1-der-chat-in-dem-du-arbeitest">Weg 1</a></td>
<td>keiner</td>
</tr>
<tr>
<td>Ein anderer Chat-Dienst mit App oder Website (z. B. ChatGPT, Gemini, Perplexity, Le Chat, Copilot, Grok)</td>
<td><a href="de-services#weg-2-ein-anderer-chat-dienst-auftrag-kopieren">Weg 2</a></td>
<td>pro Auftrag einmal kopieren und einfügen</td>
</tr>
<tr>
<td>Ein Modell auf deinem eigenen Rechner (Ollama, LM Studio)</td>
<td><a href="de-services#weg-3-lokale-modelle-auf-deinem-rechner">Weg 3</a></td>
<td>wie Weg 2, aber ohne Internetrecherche</td>
</tr>
<tr>
<td>Ein Dienst nur mit API-Schlüssel (z. B. Cohere, OpenRouter, Amazon Bedrock, Azure, Vertex AI)</td>
<td><a href="de-services#weg-4-dienste-nur-mit-api-schl%C3%BCssel">Weg 4</a></td>
<td>technisch; Schlüssel als <a href="de-services#api-schl%C3%BCssel-als-github-secret">GitHub-Secret</a>, vorerst nicht direkt aus dem Chat</td>
</tr>
<tr>
<td>Eine Recherchequelle (z. B. Semantic Scholar, OpenAlex, Brave Search)</td>
<td><a href="de-services#recherchequellen">Recherchequellen</a></td>
<td>je nach Quelle</td>
</tr>
<tr>
<td>Ein Agent für die Aufgaben-Warteschlange (z. B. GitHub Copilot, Claude Code, Codex, Jules)</td>
<td><a href="de-services#agenten-f%C3%BCr-die-aufgaben-warteschlange">Agenten</a></td>
<td>Einrichtung in GitHub</td>
</tr>
</tbody>
</table>
<a name="weg-1-der-chat-in-dem-du-arbeitest"></a><h2>Weg 1: Der Chat, in dem du arbeitest</h2>
<p>Steht bei einer Aufgabe <strong>Aktueller Chat</strong> (oder <strong>wie Standard</strong>, und der Standard ist der aktuelle Chat), erledigt GhostWriter sie direkt im Gespräch. Du klickst zum Beispiel im Abschnitt auf <strong>Recherche · Sofort</strong>, und das Ergebnis wird gespeichert.</p>
<p>Damit GhostWriter speichern kann, braucht der Chat Schreibzugriff auf GitHub; siehe <a href="de-connector">CONNECTOR-SETUP.md</a>.</p>
<a name="weg-2-ein-anderer-chat-dienst-auftrag-kopieren"></a><h2>Weg 2: Ein anderer Chat-Dienst: Auftrag kopieren</h2>
<p>Beispiel: Du schreibst mit Claude, hast aber auch Perplexity und möchtest die Recherche dort machen. Dann trägst du im Formular <strong>KI-Dienste</strong> Perplexity als deinen Dienst ein und wählst ihn bei <strong>Recherche</strong> aus.</p>
<p>So läuft eine Aufgabe dann ab:</p>
<ol>
<li><strong>Starten:</strong> Im GhostWriter-Chat öffnest du den Abschnitt und klickst auf <strong>Recherche · Sofort</strong> (Textfassung <code>RS</code>).</li>
<li><strong>Auftrag bekommen:</strong> GhostWriter sagt, dass die Recherche bei Perplexity läuft, und gibt einen fertigen <strong>Auftrag</strong> in einem grauen Kasten aus. Er enthält alles Nötige: Thema des Abschnitts, die Regeln (nichts erfinden, Quellen mit Link, Unsicherheiten kennzeichnen) und das gewünschte Antwortformat.</li>
<li><strong>Kopieren:</strong> Klick auf das Kopier-Symbol am Kasten (oder markieren und kopieren).</li>
<li><strong>Beim anderen Dienst einfügen:</strong> Öffne beim anderen Dienst einen <strong>neuen</strong> Chat, füge den Auftrag ein und schick ihn ab. Bietet der Dienst eine Websuche an, schalte sie für Recherche und Faktencheck ein.</li>
<li><strong>Antwort zurückgeben:</strong> Kopier die <strong>ganze</strong> Antwort und füge sie im GhostWriter-Chat ein. Schreib darüber eine Zeile wie „Ergebnis von Perplexity“ und, wenn du es weißt, das Modell.</li>
<li><strong>Prüfen und speichern:</strong> GhostWriter prüft das Ergebnis (Format, Quellen mit Link, Stichproben der Links), zeigt dir kurz, was drinsteht, und speichert es wie gewohnt in den Arbeits-Branch. Im Lauf steht der Dienst, den du benutzt hast.</li>
</ol>
<p>Was je Aufgabe zurückkommt:</p>
<table>
<thead>
<tr>
<th>Aufgabe</th>
<th>Was der andere Dienst liefert</th>
<th>Was GhostWriter daraus macht</th>
</tr>
</thead>
<tbody>
<tr>
<td>Recherche</td>
<td>Ergebnisse mit Quellen</td>
<td>Recherchelauf (<code>research/…/run-NNN.md</code>)</td>
</tr>
<tr>
<td>Brainstorming</td>
<td>Ideen, Gliederungsvorschläge</td>
<td>Brainstorminglauf</td>
</tr>
<tr>
<td>Schreiben</td>
<td>Manuskripttext für <strong>einen</strong> Abschnitt</td>
<td>Text im Abschnittsformular; gespeichert erst nach deiner Prüfung (Schreibfreigabe nötig)</td>
</tr>
<tr>
<td>Überarbeiten</td>
<td>überarbeiteter Text eines Abschnitts</td>
<td>wie Schreiben; Änderungen werden dir gezeigt</td>
</tr>
<tr>
<td>Faktencheck</td>
<td>Prüfbericht</td>
<td>Prüfbericht; das Manuskript wird nicht automatisch geändert</td>
</tr>
</tbody>
</table>
<p>Gut zu wissen:</p>
<ul>
<li><strong>Ein Auftrag, ein Abschnitt.</strong> Mische keine Abschnitte in einem Auftrag.</li>
<li><strong>Kosten:</strong> Arbeit in Chat-Diensten über dein Abo erzeugt in GhostWriter keinen Kosteneintrag; GhostWriter erfasst nur zusätzliche KI-API-Kosten, die über das eigene Backend entstehen (ab Weg B). Was dich dein Abo kostet, kannst du im Formular <strong>KI-Dienste</strong> unter „Kosten pro Monat“ notieren.</li>
<li><strong>Keine stille Vertretung:</strong> Ist Perplexity für die Recherche gewählt, recherchiert GhostWriter nicht heimlich selbst. Willst du es ausnahmsweise im aktuellen Chat machen, sag das ausdrücklich.</li>
<li><strong>Datenschutz:</strong> Der Auftrag enthält Teile deines Buchs. Prüf bei Diensten mit unklarer Datenverarbeitung (Hinweis im Formular), ob du das möchtest.</li>
</ul>
<a name="weg-3-lokale-modelle-auf-deinem-rechner"></a><h2>Weg 3: Lokale Modelle auf deinem Rechner</h2>
<p>Ollama und LM Studio laufen auf deinem eigenen Computer: ohne laufende Kosten, ohne dass Text das Haus verlässt, aber <strong>ohne Internetrecherche</strong>. Der Ablauf ist derselbe wie bei <a href="de-services#weg-2-ein-anderer-chat-dienst-auftrag-kopieren">Weg 2</a>: Auftrag kopieren, im lokalen Programm einfügen, Antwort zurückgeben.</p>
<p>Geeignet für Brainstorming, Schreiben und Überarbeiten. Für Recherche und Faktencheck nicht, weil Quellen nicht im Netz geprüft werden können; Aussagen daraus würden als „ungeprüft“ markiert.</p>
<a name="weg-4-dienste-nur-mit-api-schlüssel"></a><h2>Weg 4: Dienste nur mit API-Schlüssel</h2>
<p>Manche Dienste haben keine Chat-Oberfläche, sondern nur eine Programmierschnittstelle (API) mit Schlüssel, oder sie sind Plattformen für viele Modelle. Der Chat kann sie in dieser Version nicht selbst aufrufen, und einen API-Schlüssel solltest du nie in einen Chat einfügen.</p>
<p>Möglichkeiten:</p>
<ul>
<li>Viele dieser Anbieter haben zusätzlich eine Test- oder Chat-Seite („Playground“). Dort kannst du wie bei <a href="de-services#weg-2-ein-anderer-chat-dienst-auftrag-kopieren">Weg 2</a> einen Auftrag einfügen.</li>
<li>Den Schlüssel kannst du schon jetzt sicher als <a href="de-services#api-schl%C3%BCssel-als-github-secret">GitHub-Secret</a> hinterlegen. Die direkte Anbindung aus dem Chat ist für eine spätere Version mit eigener GhostWriter-Schnittstelle vorgesehen (Issue #19).</li>
</ul>
<p>Für den Einstieg empfehlen wir diese Dienste nicht.</p>
<a name="api-schlüssel-als-github-secret"></a><h2>API-Schlüssel als GitHub-Secret</h2>
<p>Für die Arbeit im Chat brauchst du <strong>keinen</strong> API-Schlüssel: ChatGPT und Claude laufen über dein Konto bzw. Abo in der App. Ein Schlüssel ist nur nötig, wenn ein Dienst <strong>ohne dich</strong> arbeiten soll, etwa ein Agent in GitHub Actions, der Aufgaben aus der Warteschlange abarbeitet, oder eine Such-API.</p>
<p><strong>Grundregel:</strong> Ein API-Schlüssel gehört <strong>nie</strong> in einen Chat, in ein Formular, in eine Datei oder in einen Commit. Chats werden gespeichert, Repositorys geteilt. Der Schlüssel liegt ausschließlich als verschlüsseltes <strong>Secret</strong> in deinem GitHub-Repository. GhostWriter speichert nur den <strong>Namen</strong> des Secrets (<code>api_key_secret</code>), nie den Wert.</p>
<p>So legst du ihn an:</p>
<ol>
<li><strong>Zugang wählen:</strong> Im Formular <strong>KI-Dienste</strong> beim Dienst auf <strong>Einstellungen</strong> (direkt neben dem Namen) und als Zugang <strong>API-Schlüssel</strong> wählen. Darunter steht der Name des Secrets, z. B. <code>OPENAI_API_KEY</code>; meist passt der Vorschlag.</li>
<li><strong>Schlüssel erstellen:</strong> Link <strong>„1. Schlüssel beim Anbieter erstellen“</strong> öffnen, dort einen neuen Schlüssel anlegen und kopieren. Viele Anbieter zeigen ihn nur einmal an. Lege nach Möglichkeit ein Ausgabenlimit fest.</li>
<li><strong>In GitHub hinterlegen:</strong> Link <strong>„2. In GitHub als Secret hinterlegen“</strong> öffnen (Repository → <em>Settings → Secrets and variables → Actions → New repository secret</em>). Als <strong>Name</strong> genau den Namen aus dem Formular eintragen, als <strong>Secret</strong> den Schlüssel einfügen, <strong>Add secret</strong>. Dafür brauchst du Admin-Rechte am Repository.</li>
<li><strong>Speichern:</strong> Im Formular <strong>Speichern</strong>. Die Action „Übersichtsdatei aktualisieren“ prüft danach, ob das Secret vorhanden ist; das Formular zeigt <strong>hinterlegt</strong> oder <strong>fehlt in GitHub</strong>. Sie liest dafür nur die Namen der Secrets, nie die Werte. Hast du das Secret erst nach dem Speichern angelegt, startest du die Prüfung unter <em>Actions → Übersichtsdatei aktualisieren → Run workflow</em> oder speicherst das Formular erneut.</li>
</ol>
<p>Gut zu wissen:</p>
<ul>
<li><strong>Versehentlich in den Chat kopiert?</strong> Den Schlüssel beim Anbieter sofort löschen und einen neuen erstellen. GhostWriter speichert ihn nicht, aber er steht im Verlauf.</li>
<li><strong>Wer nutzt das Secret?</strong> Nur GitHub Actions bzw. Agenten in deinem Repository. Der Chat kann Secrets weder lesen noch anlegen.</li>
<li><strong>Abo statt Schlüssel bei Claude Code:</strong> Mit einem Claude-Pro- oder -Max-Abo kannst du statt <code>ANTHROPIC_API_KEY</code> ein Token anlegen: auf deinem Rechner <code>claude setup-token</code> ausführen und das Ergebnis als Secret <code>CLAUDE_CODE_OAUTH_TOKEN</code> hinterlegen. Eines der beiden genügt.</li>
<li><strong>OpenAI Codex:</strong> Die Codex-Action in GitHub braucht einen API-Schlüssel (<code>OPENAI_API_KEY</code>). Codex in ChatGPT (Cloud) arbeitet dagegen über dein ChatGPT-Abo und die Verbindung zu GitHub, ohne Schlüssel.</li>
<li><strong>Plattformen</strong> wie Amazon Bedrock, Azure oder Vertex AI brauchen oft mehrere Zugangsdaten (z. B. Endpunkt und Region); trag den Hauptschlüssel ein und notiere den Rest in der <strong>Notiz</strong> (ohne geheime Werte).</li>
</ul>
<a name="recherchequellen"></a><h2>Recherchequellen</h2>
<p>Recherchequellen liefern Treffer und Belege, schreiben aber keine Texte. Sie ergänzen den Dienst, der die Recherche macht.</p>
<ul>
<li><strong>Kostenlose Kataloge wissenschaftlicher Literatur</strong> (Semantic Scholar, OpenAlex): Hakst du sie an, nennt GhostWriter sie im Rechercheauftrag, und der Recherche-Dienst durchsucht sie über seine Websuche. Kein Konto nötig.</li>
<li><strong>Such-APIs mit Schlüssel</strong> (Brave Search, Tavily, Exa, Parallel, Perplexity Sonar, SerpAPI): brauchen einen API-Schlüssel und lassen sich erst mit der eigenen Schnittstelle nutzen (<a href="de-services#weg-4-dienste-nur-mit-api-schl%C3%BCssel">Weg 4</a>). Du kannst sie schon eintragen und den Schlüssel als <a href="de-services#api-schl%C3%BCssel-als-github-secret">GitHub-Secret</a> hinterlegen, damit sie später verwendet werden.</li>
</ul>
<a name="agenten-für-die-aufgaben-warteschlange"></a><h2>Agenten für die Aufgaben-Warteschlange</h2>
<p>Die Warteschlange sind Aufgaben als Issues in GitHub (z. B. „Quelle in Abschnitt 2.3 prüfen“). Ein Agent kann ein Issue übernehmen, die Dateien bearbeiten und einen Pull Request anlegen. Standard ist <strong>manuell</strong>: Du arbeitest die Aufgaben im Chat ab.</p>
<p>Wenn du einen Agenten schon nutzt (zum Beispiel über ein GitHub-Copilot-Abo):</p>
<ol>
<li>Trag ihn im Formular <strong>KI-Dienste</strong> ein und wähl ihn bei <strong>Aufgaben-Warteschlange</strong> aus.</li>
<li>Die Einrichtung passiert beim Anbieter und in GitHub; folge dem Link <strong>Website</strong> im Formular. Meist weist man dem Agenten danach ein Issue in GitHub zu. Läuft der Agent als GitHub Action (z. B. Claude Code, Codex-Action, Gemini CLI), wähl unter <strong>Einstellungen</strong> den Zugang <strong>API-Schlüssel</strong> und hinterleg den Schlüssel als <a href="de-services#api-schl%C3%BCssel-als-github-secret">GitHub-Secret</a>. Agenten, die du in GitHub direkt zuweist (Copilot, Partner-Agenten), brauchen keinen eigenen Schlüssel.</li>
<li>Was der Agent ändert, kommt als Pull Request. <strong>Freigaben bleiben immer bei dir im Chat</strong>; ein Agent kann nichts freigeben, und ein geschlossenes Issue ist keine Freigabe.</li>
</ol>
<a name="einen-dienst-später-hinzufügen"></a><h2>Einen Dienst später hinzufügen</h2>
<ol>
<li>Projektübersicht → Roboter-Symbol <strong>KI-Dienste</strong>.</li>
<li><strong>Weitere Dienste hinzufügen</strong> aufklappen und den Dienst abhaken. Daneben führt <strong>Anleitung</strong> hierher (oder zur passenden Einrichtung) und <strong>Website</strong> zum Anbieter.</li>
<li>Unter <strong>Einstellungen</strong> (neben dem Namen des Dienstes) festhalten, wie du ihn nutzt: <strong>Zugang</strong> (Chat-App oder Website, API-Schlüssel, auf meinem Rechner …; bei API-Schlüssel der Name des <a href="de-services#api-schl%C3%BCssel-als-github-secret">GitHub-Secrets</a>), <strong>Modell</strong> (leer = Standard), <strong>Mit GitHub verbunden</strong> (nur wenn du für diese App die <a href="de-connector">Verbindung</a> eingerichtet hast), <strong>Tarif</strong>, <strong>Kosten pro Monat</strong> und eine <strong>Notiz</strong>. Aus dem Zugang ergibt sich, welcher Weg oben gilt.</li>
<li>Bei den Aufgaben auswählen, was der neue Dienst übernehmen soll.</li>
<li><strong>Speichern.</strong> Die Änderung kommt wie jede andere in den Arbeits-Branch und gilt nach „Änderungen übernehmen“.</li>
</ol>
<p>Einen Dienst nicht mehr nutzen: Haken entfernen und speichern. Aufgaben, die er hatte, fallen auf <strong>wie Standard</strong> zurück.</p>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
