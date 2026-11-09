<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-saving) · [English](en-saving) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/saving.html)

**Programmversion 0.6.0**

<a name="speichern-übernehmen-und-freigeben"></a><h1>Speichern, Übernehmen und Freigeben</h1>
<p>Deutsch · <a href="en-saving" hreflang="en" lang="en">English</a></p>
<p><a href="de-guide">Anleitung</a> · <a href="de-lifecycle">Buchablauf</a> · <a href="de-writing">Erstellungskreislauf</a> · <strong>Speichern und Übernehmen</strong></p>
<p>Ein Ergebnis im Chat ist noch nicht dauerhaft im Repository gesichert. Beim Speichern gibt es zwei Wege: Buchänderungen ändern den Arbeitsstand des Buchs; eine Gesprächssicherung bewahrt das Gespräch und seine Ergebnisse getrennt vom Manuskript. Beide Wege unterscheiden <strong>gespeichert</strong>, <strong>übernommen</strong> und <strong>inhaltlich freigegeben</strong>.</p>
<p><img alt="Speicherablauf mit getrennten Wegen für Buchänderungen und Gesprächssicherungen, ihren Zuständen und der eigenständigen inhaltlichen Freigabe" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/speichern-de.png"/></p>
<p><a href="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/speichern-de.svg">Grafik als skalierbares SVG öffnen</a></p>
<a name="buchänderungen-speichern-und-übernehmen"></a><h2>Buchänderungen speichern und übernehmen</h2>
<p>Der Assistent prüft den aktuellen Buchstand und die erforderlichen Freigaben, sammelt alle zusammengehörigen Änderungen einer Aufgabe und prüft sie gemeinsam. Erst danach werden sie als ein Änderungsschritt im gemeinsamen Änderungspaket gespeichert. Unveränderte Inhalte erzeugen keinen neuen Änderungsschritt.</p>
<p>Nach bestätigter Übertragung lautet der Stand <strong>gespeichert, noch nicht übernommen</strong>. Du kannst diesen Arbeitsstand bereits ansehen und weiterbearbeiten; die Ansichten lesen aus dem offenen Änderungspaket. Im übernommenen Buchstand stehen die Änderungen erst nach <strong>Änderungen übernehmen</strong>. Dabei bestätigst du die gezeigte aktuelle Fassung. Kommt inzwischen etwas dazu, muss die geänderte Fassung erneut gezeigt werden.</p>
<p>Wenn du für dein Buch <strong>sofort übernehmen</strong> (<code>changes.auto_merge: true</code>) bewusst aktiviert hast, werden gewöhnliche Buchänderungen nach dem Speichern automatisch übernommen. Inhaltliche Freigaben bleiben eigene ausdrückliche Entscheidungen. Eine Auflage hat immer ihr eigenes Änderungspaket und braucht eine ausdrückliche Übernahmebestätigung.</p>
<a name="gesprächsarbeit-sichern-und-wieder-aufnehmen"></a><h2>Gesprächsarbeit sichern und wieder aufnehmen</h2>
<p><strong>Session sichern</strong> hält tatsächlich zugängliche Gesprächsbeiträge, Recherche, Brainstorming samt Varianten, Entscheidungen, Entwürfe, Planung und offene Punkte fest. Eine Kurzfassung ersetzt die eigentlichen Inhalte nicht. Je geändertem Themengebiet wird ein Änderungsschritt gespeichert; je Sitzung gibt es ein gemeinsames eigenes Änderungspaket.</p>
<p>Auch ein abgeschlossener Abschnittsdialog löst diesen Sicherungsweg aus: Es steht keine Antwort aus, und die besprochenen Punkte sind beantwortet, entschieden oder ausdrücklich vertagt. Das erledigt nicht automatisch sämtliche Aufgaben des Abschnitts und erteilt keine Abschnittsfreigabe. Es gibt keine zugesicherte zeitgesteuerte Hintergrundsicherung.</p>
<p>Nach bestätigter Übertragung ist die Sitzung <strong>gesichert, noch nicht übernommen</strong>. <strong>Session übernehmen</strong> beauftragt Prüfung, Fehleranalyse, einen sicheren technischen Reparaturversuch und erneute Prüfung. Nur bei Erfolg wird das Paket übernommen. „Sofort übernehmen“ gilt für Gesprächssicherungen nicht. Manuskript und inhaltliche Freigaben bleiben bei diesem Vorgang unverändert.</p>
<p><strong>Session laden</strong> liest gesicherte Inhalte zum Weiterarbeiten, auch aus einem noch offenen Änderungspaket. Laden speichert nichts und übernimmt nichts. Fehlende Beiträge oder Anhänge bleiben sichtbar. Befehle, Ablage, Vertraulichkeit und technische Grenzen stehen in <a href="de-sessions">Session sichern und übernehmen</a>.</p>
<a name="die-zustände-auseinanderhalten"></a><h2>Die Zustände auseinanderhalten</h2>
<p>Die folgenden Begriffe beschreiben den Speicherstand; sie sind keine zusätzlichen Abschnitts- oder Kapitelzustände.</p>
<table>
<thead>
<tr>
<th>Zustand</th>
<th>Was er bedeutet</th>
</tr>
</thead>
<tbody>
<tr>
<td>Vorbereitet</td>
<td>Im Chat oder lokalen Änderungspuffer; noch nicht dauerhaft im Repository gesichert.</td>
</tr>
<tr>
<td>Gespeichert / gesichert, noch nicht übernommen</td>
<td>Die Übertragung ist bestätigt; das Änderungspaket ist noch offen.</td>
</tr>
<tr>
<td>Prüfung läuft</td>
<td>Voraussetzungen, Inhalt und aktueller Stand werden geprüft; eine Übernahme ist noch nicht bestätigt.</td>
</tr>
<tr>
<td>Übernommen</td>
<td>Das Paket ist nach bestätigter Übernahme im vorgesehenen Zielstand.</td>
</tr>
<tr>
<td>Inhaltlich freigegeben</td>
<td>Eine gesonderte ausdrückliche Entscheidung bestätigt die konkrete Textfassung.</td>
</tr>
<tr>
<td>Nicht gespeichert / weiterhin offen / blockiert</td>
<td>Ein Vorgang ist fehlgeschlagen oder wartet auf Klärung; der tatsächliche erhaltene Stand muss genannt werden.</td>
</tr>
</tbody>
</table>
<a name="freigabe-ist-eine-eigene-entscheidung"></a><h2>Freigabe ist eine eigene Entscheidung</h2>
<p><strong>Schreibfreigabe</strong> erlaubt das Schreiben; <strong>Abschnittsfreigabe</strong> bestätigt die genaue Textfassung; <strong>Kapitelfreigabe</strong> bestätigt das zusammengeführte Kapitel. Keine dieser Freigaben entsteht allein durch Speichern, eine erfolgreiche technische Prüfung oder Übernehmen. Eine zulässige inhaltliche Freigabe kann auch im noch offenen Änderungspaket protokolliert werden; die Grafik verlangt keine vorherige Übernahme.</p>
<a name="wenn-etwas-fehlschlägt"></a><h2>Wenn etwas fehlschlägt</h2>
<p>Bei zwischenzeitlich geänderten betroffenen Dateien wird vor dem Schreiben neu abgeglichen. Konflikte, fehlende Rechte und unklare Entscheidungen dürfen nicht umgangen werden. Vor einem erneuten Übernahmeversuch wird geprüft, ob der erste Versuch trotz Verbindungsfehler bereits erfolgreich war.</p>
<p>Eine Erfolgsmeldung setzt ein bestätigtes Ergebnis voraus. Ist die Übertragung erfolgreich, die Übernahme aber nicht, bleiben die Inhalte <strong>gespeichert und offen</strong>. Ist die Übertragung nicht bestätigt, darf der neue Stand nicht als dauerhaft gesichert bezeichnet werden. Vorhandene Sicherungen bleiben erhalten; der Assistent nennt den konkreten Blocker und den nächsten nötigen Schritt.</p>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
