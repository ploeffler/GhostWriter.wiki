<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](Bedienung-und-Grunds%C3%A4tze) · [English](Operation-and-principles) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/principles.html)

**Programmversion 0.6.0**

<a name="grundsätze"></a><h1>Grundsätze</h1>
<p>GhostWriter ist ein Werkzeug für Menschen, die ein Buch schreiben. Es nimmt dir Ordnung, Suche und Buchhaltung ab, damit du dich auf das Schreiben konzentrieren kannst. Was im Buch steht, entscheidest du.</p>
<p><strong>GhostWriter ist für textorientierte Bücher gedacht, nicht für Bildbände oder Fotobücher.</strong> Eine Szene entspricht einem Abschnitt; je Abschnitt höchstens ein Medium. <a href="Geplante-Mediengestaltung">Medien im Abschnitt</a> beschreibt die Vorgaben und ihren Umsetzungsstand.</p>
<a name="was-ghostwriter-tut"></a><h2>Was GhostWriter tut</h2>
<ul>
<li><strong>Ordnen:</strong> Aus deiner Idee wird im Gespräch eine Gliederung aus Kapiteln und Abschnitten. Sie bleibt jederzeit änderbar.</li>
<li><strong>Mitrecherchieren:</strong> Zu jedem Abschnitt und Kapitel kann recherchiert werden, mit Quellenangaben, die du nachprüfen kannst.</li>
<li><strong>Vorschlagen:</strong> Ziele, Kurzbeschreibungen, Abschnitte und Textentwürfe kommen als Vorschläge. Übernommen wird nur, was du übernimmst.</li>
<li><strong>Versionieren:</strong> Git hält jeden im Repository gespeicherten Stand fest. Du kannst Änderungen nachvollziehen, Fassungen vergleichen und frühere Texte gezielt wiederherstellen.</li>
<li><strong>Setzen:</strong> Aus den freigegebenen Kapiteln entsteht ein Probedruck oder eine Auflage als PDF, Word-Datei und E-Book.</li>
</ul>
<a name="versionierung-mit-git"></a><h2>Versionierung mit Git</h2>
<p>GhostWriter nutzt Git, die Versionsverwaltung aus der Softwareentwicklung, als Fundament für die Arbeit am Buch. Jeder gespeicherte Änderungsschritt erhält eine eindeutige Kennung. Damit lässt sich nachvollziehen, was geändert wurde und auf welchem Stand eine Überarbeitung beruht. Frühere Fassungen lassen sich vergleichen und gezielt wiederherstellen; Entwürfe können getrennt vom übernommenen Buchtext weiterentwickelt werden. Auflagen bleiben ihrem genauen Ausgangsstand zugeordnet.</p>
<p>Diese Historie gehört dir und liegt mit dem Manuskript in deinem eigenen Repository. Sie ist eine Stärke von GhostWriter, die auch ohne Git-Fachwissen nutzbar sein soll: Die Dialoge führen durch Speichern, Prüfen und Übernehmen; Git liefert den präzisen Versionsverlauf darunter. Im Chat besprochene, noch nicht gespeicherte Entwürfe gehören noch nicht zu dieser Historie.</p>
<p>Ein gemeinsamer Versionsverlauf bedeutet nicht, dass jeder Client bereits denselben Stand geladen hat. Chatkontext, lokale Kopie, Übersichtsdatei und Startspeicher können älter sein als GitHub. Ein verbesserter clientübergreifender Abgleich ist als <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/WORKFLOW-MODEL.md#standabgleich-zwischen-clients-geplant" hreflang="de">eigener Planungsauftrag (Repository, Deutsch)</a> erfasst; er ist noch keine zugesicherte automatische Synchronisation.</p>
<a name="was-ghostwriter-nicht-tut"></a><h2>Was GhostWriter nicht tut</h2>
<ul>
<li><strong>Kein Buch auf Knopfdruck.</strong> Ohne deine Entscheidungen, deine Erfahrung und deine Stimme entsteht kein Buch.</li>
<li><strong>Keine Freigabe ohne dich.</strong> Ein Abschnitt wird erst geschrieben, wenn du das Schreiben freigibst, und kommt erst ins Buch, wenn du ihn freigibst. Ein Kapitel erst nach deiner Kapitelfreigabe, eine Auflage erst nach deiner Bestätigung.</li>
<li><strong>Nichts Erfundenes als Tatsache.</strong> Unsichere Aussagen werden markiert (<code>[QUELLE PRÜFEN …]</code> und ähnliche Marker); solange ein Marker offen ist, kann ein Abschnitt nicht in eine Auflage.</li>
<li><strong>Keine stillen Änderungen.</strong> Was gespeichert wird, siehst du vorher; übernommen wird erst nach deiner Bestätigung (außer du schaltest das für dein Repository bewusst ein).</li>
<li><strong>Keine Bindung an einen Anbieter.</strong> Du wählst, welcher KI-Dienst recherchiert, schreibt oder prüft, auch mehrere nebeneinander.</li>
</ul>
<a name="projektregeln"></a><h2>Projektregeln</h2>
<p>Die globalen KI-Einstellungen stehen in <code>ghostwriter.yml</code> und gelten für Recherche, Brainstorming, Schreiben, Überarbeiten und Faktencheck. Sie lassen sich nicht stillschweigend abschwächen:</p>
<table>
<thead>
<tr>
<th>Regel</th>
<th>Wert</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td>Halluzinationsschutz</td>
<td><code>strict</code></td>
<td>nichts erfinden; Wissenslücken offen sagen</td>
</tr>
<tr>
<td>Quellen</td>
<td><code>required</code></td>
<td>Aussagen mit tatsächlich geprüften Quellen belegen</td>
</tr>
<tr>
<td>Unsicherheiten</td>
<td><code>explicit</code></td>
<td>unsichere Stellen sichtbar markieren</td>
</tr>
<tr>
<td>Kreativität</td>
<td><code>balanced</code></td>
<td>Beispiele und Bilder ja, aber keine verfälschten Fakten</td>
</tr>
<tr>
<td>Internetrecherche</td>
<td><code>research</code></td>
<td>bei Recherchen aktiv suchen; ohne Suche das ausdrücklich sagen</td>
</tr>
</tbody>
</table>
<p>Welcher KI-Dienst welche Aufgabe übernimmt, ist je Buch wählbar (<code>ghostwriter.yml</code> → <code>ai_providers</code>, Formular „KI-Dienste“). Die möglichen Dienste stehen in <a href="https://github.com/ploeffler/GhostWriter/blob/main/providers.yml" hreflang="de"><code>providers.yml</code> (Repository, Deutsch)</a> und <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/PROVIDERS.md" hreflang="de">PROVIDERS.md (Repository, Deutsch)</a>; wie man sie nutzt, in <a href="KI-Dienste-nutzen">DIENSTE-NUTZEN.md</a>.</p>
<a name="bilder-und-visuelle-referenzen"></a><h2>Bilder und visuelle Referenzen</h2>
<p>Bilder gehören zum Buchmaterial und können jederzeit nachträglich hochgeladen werden. Sie lassen sich beispielsweise einer Person, einem Ort, einem Gegenstand, einem Kapitel oder einem Abschnitt zuordnen.</p>
<p>Dabei wird unterschieden zwischen:
- <strong>Buchbild:</strong> Das Bild soll im Buch bzw. in einer späteren Ausgabe erscheinen.
- <strong>Erstellungsreferenz:</strong> Das Bild soll bei späteren Bild-Erstellungen als visuelle Vorlage berücksichtigt werden.
- <strong>Beides:</strong> Das Bild wird gespeichert und zusätzlich als Referenz im Erstellungspfad verwendet.</p>
<p>Das Hochladen allein aktiviert keine Referenzfunktion. Die Autorin oder der Autor entscheidet ausdrücklich, ob und wofür ein Bild als Referenz dienen soll. Herkunft, Urheber und bekannte Nutzungsrechte werden mit dem Bild dokumentiert. Nur dauerhaft gespeicherte und ausdrücklich übernommene Bilder können zuverlässig in späteren Ausgaben verwendet werden. Die getrennte Verwaltung und Verwendung visueller Referenzen im Erstellungspfad ist in <a href="Bilder-und-Referenzen">Bilder und visuelle Referenzen</a> spezifiziert.</p>
<a name="grundprinzip"></a><h2>Grundprinzip</h2>
<p><strong>Buch → Kapitel → Abschnitte → Recherche- und Brainstormingläufe → Manuskript → Abschnittsfreigabe → Kapitelzusammenführung → Kapitelfreigabe → Auflage.</strong></p>
<ul>
<li>Ein Abschnitt ist die kleinste Einheit für Recherche und Schreiben. Jedes Kapitel hat mindestens einen und beliebig viele Abschnitte.</li>
<li>Kapitel und Abschnitte lassen sich jederzeit ergänzen, umbenennen und neu ordnen; ihre internen Kennungen bleiben stabil.</li>
<li>Ein Kapitel kann erst zusammengeführt und freigegeben werden, wenn alle seine Abschnitte freigegeben sind.</li>
<li>Mehrere Bücher können in einem Repository liegen, jedes auf einem eigenen Branch (Bibliothek, <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/DATA-MODEL.md" hreflang="de">DATA-MODEL.md (Repository, Deutsch)</a>).</li>
</ul>
<a name="zum-startprompt"></a><h2>Zum Startprompt</h2>
<p>Ein Link auf <code>START.md</code> in einem Chat lädt deren Inhalt nicht automatisch. Mit einer GitHub-Verbindung liest der Assistent die Datei selbst, sobald du den Link zu deinem Repository schickst; ohne Verbindung hängst du <code>START.md</code> an oder kopierst den Startprompt aus der Datei. Eine eigene GhostWriter-Schnittstelle, die das übernimmt, ist für später geplant.</p>
<a name="ki-im-buch"></a><h2>KI im Buch</h2>
<p>GhostWriter wurde mit Unterstützung von Claude (Anthropic) entwickelt; dieser Hinweis steht in der Dokumentation, nie in deinem Buch. Ob und wie dein Buch die Mitarbeit von KI erwähnt, entscheidest du (geplant: eigene Angabe im Buch, #78).</p>
<a name="unterlagen"></a><h2>Unterlagen</h2>
<ul>
<li>Grafische Abläufe: <a href="Buchablauf">Buchablauf</a> · <a href="Schreiben-und-%C3%9Cberarbeiten">Erstellungskreislauf</a> · <a href="Speichern-und-%C3%9Cbernehmen">Speichern und Übernehmen</a></li>
<li><a href="Einrichten-und-loslegen">Anleitung</a>: Schritt für Schritt vom leeren Repository zur ersten Auflage</li>
<li><a href="Ansichten-im-Chat">So sieht es aus</a>: die Dialoge im Chat</li>
<li><a href="Texte-pr%C3%BCfen">Qualitätssicherung</a>: allgemeine redaktionelle Prüfung und individuelles Buchprofil</li>
<li><a href="https://github.com/ploeffler/GhostWriter/blob/main/START.md" hreflang="de">START.md (Repository, Deutsch)</a>: verbindliche Arbeitsanweisung für den Assistenten</li>
<li><a href="Updates-%28Deutsch%29">Automatische Updates</a>, auch „Von v0.5 auf v0.6“</li>
<li><a href="KI-Dienste-nutzen">KI-Dienste nutzen</a> · <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/PROVIDERS.md" hreflang="de">KI-Anbieter (Repository, Deutsch)</a> · <a href="Chat-Apps-%28Deutsch%29">Chat-Apps</a> · <a href="Verbindung-einrichten">Connector einrichten</a></li>
<li><a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/DATA-MODEL.md" hreflang="de">Datei- und Statusmodell (Repository, Deutsch)</a> · <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/ARCHITECTURE.md" hreflang="de">Architektur (Repository, Deutsch)</a> · <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/WORKFLOW-MODEL.md" hreflang="de">Workflow-Modell (Repository, Deutsch)</a> · <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/INTEGRATION.md" hreflang="de">Integration (Repository, Deutsch)</a> · <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/CONTEXT.md" hreflang="de">Buchkontext (Repository, Deutsch)</a></li>
<li><a href="Bilder-und-Referenzen">Bilder und visuelle Referenzen</a>: Upload, Freigabe und gezielte Verwendung im Erstellungspfad</li>
<li>Produktclip</li>
</ul>



