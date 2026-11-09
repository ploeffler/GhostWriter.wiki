<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-media) · [English](en-media) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/media.html)

**Programmversion 0.6.0**

<a name="medien-im-abschnitt"></a><h1>Medien im Abschnitt</h1>
<p>Deutsch · <a href="en-media" hreflang="en" lang="en">English</a></p>
<p><strong>GhostWriter ist für textorientierte Bücher gedacht, nicht für Bildbände oder Fotobücher. Eine Szene entspricht einem Abschnitt; ein Abschnitt enthält höchstens ein Medium, etwa eine Illustration oder eine Grafik.</strong></p>
<a name="verbindliche-vorgaben"></a><h2>Verbindliche Vorgaben</h2>
<p>Die folgenden Vorgaben wurden am 8. November 2026 bestätigt. Sie beschreiben das gewünschte Produktverhalten. Die Begrenzung auf ein Medium, die Platzierung mit Textumfluss und der Breitenregler sind im aktuellen Programm noch nicht umgesetzt.</p>
<a name="ein-medium-je-abschnitt"></a><h3>Ein Medium je Abschnitt</h3>
<p>Ein Abschnitt bildet eine Szene ab und kann ohne Medium auskommen oder genau ein Medium enthalten. Soll eine weitere Szene mit einem weiteren Medium ins Buch, wird dafür ein eigener Abschnitt angelegt. Auch das mehrfache Einfügen desselben Bildes zählt als mehrere Platzierungen und erfüllt die Begrenzung nicht.</p>
<p>Gespeicherte Varianten und reine Referenzbilder sind noch keine Platzierungen im Manuskript. Referenzfreigabe, Auswahl für einen Erstellungsauftrag und Freigabe zur Buchausgabe bleiben getrennte Entscheidungen. Siehe <a href="de-images">Bilder und visuelle Referenzen</a>.</p>
<p><strong>Ein Medium eigenständig vor oder nach einem Textabschnitt zeigen:</strong> Dafür einen eigenen Abschnitt anlegen, der nur das Bild oder die Grafik enthält. Dieser Medienabschnitt wird in der Gliederung unmittelbar vor oder nach dem betreffenden Textabschnitt eingeordnet. Er zählt als eigener Abschnitt mit höchstens einem Medium; Bild- und Abschnittsfreigaben gelten weiterhin.</p>
<a name="position-und-textumfluss"></a><h3>Position und Textumfluss</h3>
<p>Das Medium steht <strong>im Abschnittstext mit Textumfluss</strong>, nicht als eigenständiges Seitenlayout für einen Bildband. Die Platzierung bietet sechs Möglichkeiten:</p>
<table>
<thead>
<tr>
<th>Vertikal</th>
<th>Links</th>
<th>Mittig</th>
<th>Rechts</th>
</tr>
</thead>
<tbody>
<tr>
<td>Oben</td>
<td>oben links</td>
<td>oben mittig</td>
<td>oben rechts</td>
</tr>
<tr>
<td>Unten</td>
<td>unten links</td>
<td>unten mittig</td>
<td>unten rechts</td>
</tr>
</tbody>
</table>
<p>Die Auswahl beschreibt die Lage innerhalb des Abschnitts. Ein fester Platz am oberen oder unteren Seitenrand wurde nicht beauftragt. Wie der Text bei der gewählten Größe und Position um das Medium läuft, muss in den unterstützten Ausgabeformaten praktisch geprüft werden.</p>
<a name="größe-als-anteil-der-seitenbreite"></a><h3>Größe als Anteil der Seitenbreite</h3>
<p>Ein <strong>Schieberegler mit Prozentanzeige</strong> stellt die Breite des Mediums als Anteil der nutzbaren Seitenbreite innerhalb der Ränder ein. Die Höhe folgt proportional; das Seitenverhältnis bleibt erhalten. Bei einer fließenden E-Book-Ausgabe ist die nutzbare Lesebreite die entsprechende Bezugsgröße.</p>
<p>Position und Breite bestimmen gemeinsam den Textumfluss. Fehlende Druckauflösung und unleserliche Grafikbeschriftungen müssen sichtbar gemeldet werden. Die Größenwahl ersetzt weder die Bildfreigabe noch eine ausdrücklich nötige Bestätigung zur Verkleinerung der gespeicherten Bilddatei; Layoutgröße und Originaldatei sind verschiedene Dinge.</p>
<a name="stand-nach-dem-lokalen-funktionstest"></a><h2>Stand nach dem lokalen Funktionstest</h2>
<table>
<thead>
<tr>
<th>Teil</th>
<th>Tatsächlicher Stand</th>
</tr>
</thead>
<tbody>
<tr>
<td>Illustration und Referenzbild</td>
<td>Aufnahme, Auswahl, Referenzprotokoll und Freigabeschranken vorhanden.</td>
</tr>
<tr>
<td>Beschriftetes Diagramm</td>
<td>Separat erstellen und als PNG aufnehmen möglich; der allgemeine Bildprompt verbietet derzeit Schrift.</td>
</tr>
<tr>
<td>Höchstens ein Medium</td>
<td>Noch keine technische Sperre: Der Negativtest mit zwei Bildern im selben Abschnitt wurde akzeptiert.</td>
</tr>
<tr>
<td>Position und Textumfluss</td>
<td>Noch nicht umgesetzt; die Ausgabe setzt Bilder derzeit auf volle Satzbreite.</td>
</tr>
<tr>
<td>Breitenregler</td>
<td>Noch keine Auswahl im Bildformular; die Ausgabe verwendet fest <code>width=100%</code>.</td>
</tr>
<tr>
<td>Medienabschnitt im PDF</td>
<td>Inhalt wird ausgegeben; Überschrift und Grafik können auf verschiedene Seiten rutschen. Auch Entwurfsvermerke können sich vom Bild lösen.</td>
</tr>
<tr>
<td>Alternativtext</td>
<td>Gespeichert, aber bei DOCX und EPUB wird bisher die Bildunterschrift statt des ausführlichen Alternativtexts ausgegeben.</td>
</tr>
</tbody>
</table>
<p>Vor Abschluss der Umsetzung sind alle sechs Positionen, Größenänderungen, Seitenwechsel und Textumfluss in PDF, DOCX und EPUB zu prüfen. Nicht unterstützte Einstellungen müssen sichtbar gemeldet werden. Ein erfolgreiches Speichern allein ist kein Nachweis einer richtigen Platzierung.</p>
<p><a href="de-lifecycle">Buchablauf</a> · <a href="de-writing">Erstellungskreislauf</a> · <a href="de-saving">Speichern und Freigeben</a></p>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
