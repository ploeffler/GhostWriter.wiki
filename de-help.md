<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-help) · [English](en-help) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/help.html)

**Programmversion 0.6.0**

<a name="hilfe-befehle-und-beispielprompts"></a><h1>Hilfe: Befehle und Beispielprompts</h1>
<p>Deutsch · <a href="en-help" hreflang="en" lang="en">English</a></p>
<p>Schicke <strong>Hilfe</strong> im Chat. Du erhältst eine kurze Befehlsübersicht und die Kürzel der aktuellen Ansicht. Mit <strong>Hilfe Änderungspakete</strong>, <strong>Hilfe Session</strong> oder <strong>Hilfe Befehle</strong> kannst du gezielt nachlesen. Hilfe liest nur; sie speichert, übernimmt und bestätigt nichts. Der Assistent nennt offen, wenn ein Befehl in der verwendeten Umgebung mangels Werkzeugen nicht ausführbar ist.</p>
<a name="kurze-befehlsübersicht"></a><h2>Kurze Befehlsübersicht</h2>
<table>
<thead>
<tr>
<th>Du schreibst</th>
<th>Das passiert</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Start</code> oder <code>Bibliothek</code></td>
<td>Bücher anzeigen</td>
</tr>
<tr>
<td><code>Übersicht</code></td>
<td>Aktuelles Buch anzeigen</td>
</tr>
<tr>
<td><code>Kapitel 2</code> oder <code>Abschnitt 2.3</code></td>
<td>Gewünschte Stelle öffnen</td>
</tr>
<tr>
<td><code>Neues Buch: Mein Titel</code></td>
<td>Formular für ein neues Buch öffnen</td>
</tr>
<tr>
<td><code>Neues Kapitel</code></td>
<td>Formular für ein neues Kapitel öffnen</td>
</tr>
<tr>
<td><code>Session sichern</code></td>
<td>Gesprächsarbeit dauerhaft in einem Änderungspaket sichern</td>
</tr>
<tr>
<td><code>Chat sichern</code> oder <code>Chat speichern</code></td>
<td>Dasselbe wie „Session sichern“</td>
</tr>
<tr>
<td><code>Session laden</code></td>
<td>Gesicherten Gesprächsstand zum Weiterarbeiten laden; nichts übernehmen</td>
</tr>
<tr>
<td><code>Session übernehmen</code></td>
<td>Änderungspaket zur Sitzung prüfen, bei Fehlern analysieren und sichere Reparatur versuchen, erneut prüfen und übernehmen</td>
</tr>
<tr>
<td><code>Änderungen übernehmen</code></td>
<td>Die Bestätigung für die gesammelten Buchänderungen öffnen; erst die eindeutige Bestätigung übernimmt das gezeigte Paket</td>
</tr>
<tr>
<td><code>Figuren</code> oder <code>Figuren vorschlagen</code></td>
<td>Figuren anzeigen oder Vorschläge aus dem Text erarbeiten</td>
</tr>
<tr>
<td><code>Bilder 2.3</code></td>
<td>Bilder des Abschnitts verwalten</td>
</tr>
<tr>
<td><code>Ausgabe</code> oder <code>Umschlag</code></td>
<td>Ausgabeoptionen öffnen</td>
</tr>
<tr>
<td><code>Probedruck</code></td>
<td>Vorschau bauen lassen; keine veröffentlichte Auflage</td>
</tr>
<tr>
<td><code>Auflage</code></td>
<td>Formular für eine neue Auflage öffnen</td>
</tr>
<tr>
<td><code>Nur Text</code></td>
<td>Darstellung auf Text umstellen</td>
</tr>
<tr>
<td><code>Einfacher Modus</code></td>
<td>Knappe, verständliche Antworten</td>
</tr>
<tr>
<td><code>Erweiterte Antworten an</code></td>
<td>Technische Einzelheiten einschalten</td>
</tr>
</tbody>
</table>
<a name="änderungspakete-schnüren-und-übernehmen"></a><h2>Änderungspakete schnüren und übernehmen</h2>
<p>Ein <strong>Änderungspaket</strong> bündelt zusammengehörige gespeicherte Änderungen. GitHub nennt es Pull Request oder PR. <strong>Schnüren</strong> heißt: Ergebnisse ordnen, die zugehörigen Dateien speichern und sie in einem gemeinsamen Paket zur Prüfung bereitstellen. Bei einer Sitzung erhält jedes geänderte zusammenhängende Themengebiet einen eigenen gespeicherten Änderungsschritt: Recherche, Brainstorming, Entscheidungen, Entwürfe, Planung und Gesprächsstand. Diese Schritte bilden gemeinsam ein Änderungspaket pro Sitzung; nicht für jede Nachricht ein neues Paket.</p>
<p>Mit <strong>Session sichern</strong> wird dieses Paket geschnürt bzw. ergänzt. Nach abgeschlossenem Dialog über offene Abschnittspunkte passiert die Sicherung auch automatisch. Eine offene Frage oder ausstehende Antwort verhindert diesen automatischen Auslöser; ausdrückliche Vertagungen werden mitgesichert. Mit <strong>Session laden</strong> liest du die Sicherung. Mit <strong>Session übernehmen</strong> lässt du das Paket prüfen und in den vorgesehenen Projektstand übernehmen. Details und technische Grenzen stehen in <a href="de-sessions">Session-Sicherung</a>.</p>
<table>
<thead>
<tr>
<th>Meldung</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td>Vorbereitet</td>
<td>Inhalte zusammengestellt, dauerhafte Speicherung noch nicht bestätigt</td>
</tr>
<tr>
<td>Im Repository gespeichert / Änderungspaket gespeichert</td>
<td>Benannte Inhalte erfolgreich übertragen und im Repository bestätigt; Paket kann noch offen sein</td>
</tr>
<tr>
<td>Geprüft</td>
<td>Die genannten Prüfungen sind erfolgt; noch keine Übernahme zugesichert</td>
</tr>
<tr>
<td>Übernommen</td>
<td>Das geprüfte Änderungspaket wurde erfolgreich in den vorgesehenen Projektstand übernommen (technisch: Merge)</td>
</tr>
<tr>
<td>Freigegeben</td>
<td>Eigene ausdrückliche Entscheidung über einen Text, ein Kapitel, ein Bild oder eine Auflage</td>
</tr>
</tbody>
</table>
<p>Eine grüne Speichermeldung darf nur nach bestätigter Übertragung erscheinen und muss ihren Umfang nennen. „Abschnitt gespeichert“ bedeutet nicht automatisch „Gespräch gesichert“. Eine Sitzungssicherung speichert Gesprächsarbeit; sie ändert kein Manuskript. Eine Übernahme ersetzt keine inhaltliche Freigabe. Reguläre Buchänderungen können bei bewusst eingeschaltetem „sofort übernehmen“ direkt übernommen werden; Änderungspakete zu Sitzungen brauchen weiterhin <strong>Session übernehmen</strong>.</p>
<a name="beispielprompts-zum-weiterarbeiten"></a><h2>Beispielprompts zum Weiterarbeiten</h2>
<p>Diese Beispiele sind normale Arbeitsaufträge, keine Abkürzungen, die Freigaben umgehen:</p>
<ul>
<li>„Welche Fragen sind in Abschnitt 2.3 noch offen?“</li>
<li>„Recherchiere zu dieser Frage und nenne Quellen und Unsicherheiten.“</li>
<li>„Sammeln wir drei mögliche Einstiege für Abschnitt 2.3.“</li>
<li>„Zeige mir unsere Entscheidungen, verworfenen Ideen und offenen Punkte.“</li>
<li>„Was ist bereits gespeichert und was liegt nur in diesem Gespräch?“</li>
<li>„Welche Änderungen enthält dieses Änderungspaket?“</li>
<li>„Einpflegen in Kapitel 2: <neue material="" notiz="" oder="">“</neue></li>
<li>„Kapitel 2 nachziehen. Nur analysieren.“</li>
</ul>
<p>Für Recherche und Schreiben gibt es im geöffneten Abschnitt die Kürzel <strong>RS</strong> (Recherche sofort) und <strong>GS</strong> (Ghostwriting sofort; Schreibfreigabe erforderlich). <strong>M</strong> öffnet in der Buchübersicht die Bestätigung für gesammelte Änderungen, wenn welche vorhanden sind. Kürzel gelten im Kontext der zuletzt angezeigten Ansicht; die vollständige Zuordnung steht in <a href="https://github.com/ploeffler/GhostWriter/blob/main/templates/ui/BEFUELLUNG.md#textfassung-ohne-widgets" hreflang="de">Textfassung und Kürzel (Repository, Deutsch)</a>. Weitere Abläufe: <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/NACHZIEHEN.md" hreflang="de">Einpflegen und Nachziehen (Repository, Deutsch)</a>, <a href="de-guide">Anleitung</a>.</p>
<a name="ausgabe-bei-hilfe-im-chat"></a><h2>Ausgabe bei Hilfe im Chat</h2>
<p>Der Assistent liest diese Hilfe und die aktuelle Ansicht. Bei <strong>Hilfe</strong> zunächst nur etwa acht bis zwölf passende Befehle mit knapper Wirkung und den Hinweis auf die drei Themenhilfen zeigen; nicht diese ganze Datei ausgeben. <strong>Hilfe Befehle</strong> zeigt die Befehlsübersicht, <strong>Hilfe Änderungspakete</strong> erklärt Schnüren, Speichern, Prüfen und Übernehmen mit den Statusunterschieden, <strong>Hilfe Session</strong> erklärt Sichern, automatischen Abschnittsabschluss, Laden und Übernehmen. Aktuelle Kürzel nur nennen, wenn die Ansicht bekannt ist. Hilfe kann ohne ausgewähltes Buch angezeigt werden; keinen Projektstand erfinden. Englische Eingaben <code>Help</code>, <code>Help commands</code>, <code>Help changes</code> und <code>Help sessions</code> sinngemäß behandeln und die Ausgabe in der gewählten Bediensprache formulieren.</p>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
