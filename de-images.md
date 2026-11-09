<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-images) · [English](en-images) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/images.html)

**Programmversion 0.6.0**

<a name="bilder-und-visuelle-referenzen"></a><h1>Bilder und visuelle Referenzen</h1>
<p><a href="en-images" hreflang="en" lang="en">English</a> · Deutsch</p>
<p><strong>GhostWriter ist nicht für Bildbände oder Fotobücher gedacht. Eine Szene entspricht einem Abschnitt; je Abschnitt höchstens ein Medium.</strong> Die sechs Positionen, Textumfluss und der Breiten-Schieberegler sind in <a href="de-media">Medien im Abschnitt</a> festgelegt. Diese neuen Layoutfunktionen und die technische Mengenbegrenzung sind noch nicht umgesetzt.</p>
<a name="zweck-und-geltungsbereich"></a><h2>Zweck und Geltungsbereich</h2>
<p>Diese Anforderung gilt für <strong>alle GhostWriter-Bücher</strong> und alle Buchtypen. Sie ergänzt die bestehende Illustrationsfunktion (#54) um eine eigenständige Verwaltung hochgeladener Bilder, die als visuelle Referenzen in spätere Erstellungsaufträge einbezogen werden können.</p>
<p>Die Spezifikation beschreibt das gewünschte Produktverhalten. Sie behauptet nicht, dass der vollständige Referenzbild-Workflow bereits implementiert ist.</p>
<a name="zwei-getrennte-rollen"></a><h2>Zwei getrennte Rollen</h2>
<p>Ein Bild kann eine oder beide Rollen erhalten:</p>
<ul>
<li><strong>Buchbild / Illustration:</strong> Das Bild ist für die Verwendung im Manuskript oder in einer Buchausgabe vorgesehen.</li>
<li><strong>Visuelle Referenz:</strong> Das Bild dient als Vorlage für einen späteren Erstellungsauftrag, etwa zur Wahrung des Aussehens einer Person oder Figur, eines Ortes, Gegenstands, Kostüms oder einer wiederkehrenden Szene.</li>
</ul>
<p>Die Rollen sind unabhängig voneinander. Ein hochgeladenes Foto wird nicht automatisch zur Buchillustration und nicht automatisch zur Erstellungsreferenz. Die bestehende Illustrationsverwaltung und ihre Freigabe für die Buchausgabe bleiben davon unberührt.</p>
<a name="nachträglicher-upload"></a><h2>Nachträglicher Upload</h2>
<p>Bilder müssen jederzeit nach der Einrichtung eines Buchprojekts hochgeladen werden können. Der Upload ist nicht auf den Wizard oder die Erstanlage des Buches beschränkt.</p>
<p>Beim Ablegen kann der Benutzer das Bild zuordnen zu:</p>
<ul>
<li>einer Person oder Figur,</li>
<li>einem Ort,</li>
<li>einem Gegenstand,</li>
<li>einer Szene oder Situation,</li>
<li>einem Kapitel oder Abschnitt,</li>
<li>dem gesamten Buchprojekt,</li>
<li>oder mehreren passenden Bezugspunkten.</li>
</ul>
<p>Mehrere Bilder dürfen demselben Bezugspunkt zugeordnet werden. Bereits vorhandene Bilder müssen später ergänzt, ersetzt, deaktiviert oder neu zugeordnet werden können, ohne frühere Aufträge und deren Historie zu verändern.</p>
<a name="metadaten-und-freigabe"></a><h2>Metadaten und Freigabe</h2>
<p>Zu einem Bild sollen mindestens nachvollziehbar gespeichert werden:</p>
<ul>
<li>stabile Bild-ID und Dateipfad,</li>
<li>ursprünglicher Dateiname,</li>
<li>zugeordnete Projektelemente,</li>
<li>Rolle(n): Buchbild, visuelle Referenz oder beides,</li>
<li>kurze Beschreibung des sichtbaren Inhalts und des beabsichtigten Referenzzwecks,</li>
<li>Herkunft (z. B. eigenes Foto, bereitgestellte Datei, lizenzierte Quelle),</li>
<li>bekannte Urheber-, Lizenz- und Einwilligungsinformationen,</li>
<li>Upload-Zeitpunkt und Status.</li>
</ul>
<p>Für visuelle Referenzen gelten getrennte, ausdrückliche Entscheidungen:</p>
<ol>
<li><strong>Nur gespeichert:</strong> Das Bild ist Material im Projekt, wird aber nicht automatisch verwendet.</li>
<li><strong>Als Referenz freigegeben:</strong> Das Bild darf bei passenden Erstellungsaufträgen angeboten und nach Auswahl verwendet werden.</li>
<li><strong>Deaktiviert / zurückgezogen:</strong> Das Bild bleibt in der Historie erhalten, darf aber nicht mehr in neue Aufträge einfließen.</li>
</ol>
<p>Ein Upload allein ist niemals eine Freigabe. Bei Personenbildern sind insbesondere Einwilligung, Nutzungsrechte und der vom Benutzer angegebene Verwendungszweck zu beachten.</p>
<a name="verwendung-im-erstellungspfad"></a><h2>Verwendung im Erstellungspfad</h2>
<p>Vor einem passenden Erstellungsauftrag zeigt GhostWriter die verfügbaren, freigegebenen Referenzbilder an, die zum gewählten Bezugspunkt passen. Der Benutzer entscheidet ausdrücklich, welche davon für genau diesen Auftrag verwendet werden.</p>
<p>Der Ablauf:</p>
<ol>
<li>Erstellungsauftrag und Bezugspunkt bestimmen, z. B. „Porträt von Figur X“ oder „Illustration für Abschnitt 3.2“.</li>
<li>Passende, freigegebene Referenzbilder anzeigen.</li>
<li>Auswahl durch den Benutzer ermöglichen; keine automatische Übernahme allein aufgrund einer Zuordnung.</li>
<li>Ausgewählte Referenzen zusammen mit dem Auftrag an den Bilddienst bzw. den Erstellungsprozess übergeben, soweit der Dienst Bildreferenzen unterstützt.</li>
<li>Im Auftragsprotokoll festhalten, welche Referenz-IDs tatsächlich verwendet wurden.</li>
<li>Ergebnis wie bisher prüfen und ausdrücklich freigeben, bevor es als Buchillustration in das Manuskript bzw. die Ausgabe übernommen wird.</li>
</ol>
<p>Wenn der verwendete Dienst keine Bildreferenzen unterstützt, muss GhostWriter dies offen anzeigen. Das Bild darf dann nicht als tatsächlich übermittelte Referenz ausgegeben werden. Eine textliche Beschreibung kann als Ersatz vorgeschlagen werden, muss aber als solche kenntlich sein.</p>
<a name="wiederverwendbarkeit-und-nachvollziehbarkeit"></a><h2>Wiederverwendbarkeit und Nachvollziehbarkeit</h2>
<ul>
<li>Freigegebene Referenzen können bei späteren Aufträgen erneut ausgewählt werden, auch in anderen Kapiteln desselben Buches.</li>
<li>Eine Zuordnung zu einer Figur oder einem anderen Projektelement macht das Bild auffindbar, bedeutet aber keine automatische Verwendung.</li>
<li>Jeder Auftrag speichert seine konkrete Referenzauswahl. Änderungen an einer Bilddatei oder deren Freigabestatus verändern vergangene Auftragsprotokolle nicht.</li>
<li>Bei mehreren Referenzen muss der Benutzer sie einzeln auswählen können; GhostWriter darf widersprüchliche oder veraltete Referenzen nicht stillschweigend priorisieren.</li>
<li>Referenzbilder werden nicht automatisch in den Buchsatz oder eine veröffentlichte Ausgabe aufgenommen.</li>
</ul>
<a name="abgrenzung-zur-bestehenden-illustrationsfunktion"></a><h2>Abgrenzung zur bestehenden Illustrationsfunktion</h2>
<p>Die bestehende Funktion #54 verwaltet erzeugte bzw. bereitgestellte Illustrationen abschnittsbezogen und kennt deren Entwurf- und Freigabestatus für die Buchausgabe. Die neue Referenzverwaltung ergänzt dies, ersetzt es aber nicht.</p>
<p>Insbesondere darf die technische Umsetzung nicht einfach jedes hochgeladene Referenzbild als Illustration behandeln oder ungeprüft in <code>chapters/&lt;kapitel&gt;/images/</code> ablegen. Die dauerhafte Ablage und Metadatenstruktur für Referenzmaterial ist im Rahmen der Umsetzung mit dem bestehenden Datenmodell abzustimmen. Bestehende Bilddateien und das aktuelle <code>schemas/image.schema.json</code> dürfen nicht rückwirkend inkompatibel werden.</p>
<a name="abnahmekriterien"></a><h2>Abnahmekriterien</h2>
<ul>
<li>[ ] Bilder können jederzeit nachträglich in jedes GhostWriter-Buch hochgeladen werden.</li>
<li>[ ] Bilder können Personen/Figuren, Orten, Gegenständen, Szenen, Kapiteln, Abschnitten oder dem Gesamtprojekt zugeordnet werden.</li>
<li>[ ] Buchbild und visuelle Referenz sind getrennte Rollen; beide können gleichzeitig gesetzt sein.</li>
<li>[ ] Upload und Zuordnung aktivieren keine Referenz automatisch.</li>
<li>[ ] Referenzfreigabe und Auswahl für einen konkreten Auftrag erfordern eine ausdrückliche Benutzerentscheidung.</li>
<li>[ ] Der Erstellungspfad übergibt nur die für diesen Auftrag ausgewählten Referenzen.</li>
<li>[ ] Nicht unterstützte Referenzübergabe durch einen Dienst wird transparent angezeigt.</li>
<li>[ ] Verwendete Referenz-IDs werden im jeweiligen Auftragsprotokoll festgehalten.</li>
<li>[ ] Zurückgezogene Referenzen werden nicht in neuen Aufträgen verwendet; die Historie bleibt erhalten.</li>
<li>[ ] Referenzbilder gelangen nicht ohne separate Freigabe in Manuskript oder Buchausgabe.</li>
<li>[ ] Die Funktion gilt einheitlich für alle Bücher und ist nicht an ein einzelnes Buchprojekt gebunden.</li>
</ul>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
