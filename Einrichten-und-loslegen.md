<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](Einrichten-und-loslegen) · [English](Set-up-and-start) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/guide.html)

**Programmversion 0.6.0**

<a name="anleitung-vom-leeren-repository-zur-ersten-auflage"></a><h1>Anleitung: vom leeren Repository zur ersten Auflage</h1>
<p>Deutsch · <a href="Set-up-and-start" hreflang="en" lang="en">English</a></p>
<p>Diese Anleitung führt einmal durch den ganzen Weg. Du brauchst ein GitHub-Konto und einen KI-Chat-Assistenten, idealerweise mit GitHub-Verbindung und Internetrecherche. Git, die Versionsverwaltung aus der Softwareentwicklung, sichert die gespeicherten Buchstände und macht Änderungen vergleichbar und wiederherstellbar. Die Bedienung läuft im Chat; Git-Kenntnisse sind dafür nicht erforderlich.</p>
<p>Die drei grafischen Übersichten haben eigene Seiten:</p>
<ul>
<li><a href="Buchablauf">Buchablauf</a>: von <strong>Neues Buch</strong> über den wiederkehrenden Kapitelkreis zur fertigen Auflage.</li>
<li><a href="Schreiben-und-%C3%9Cberarbeiten">Erstellungskreislauf</a>: einen Abschnitt mit Recherche, Brainstorming, neuen Eingaben und Überarbeitungen entwickeln.</li>
<li><a href="Speichern-und-%C3%9Cbernehmen">Speichern, Übernehmen und Freigeben</a>: Buchänderungen und Gesprächssicherung, ihre Zustände und getrennten Bestätigungen.</li>
</ul>
<p><strong>Für textorientierte Bücher, nicht für Bildbände oder Fotobücher:</strong> Eine Szene entspricht einem Abschnitt; pro Abschnitt höchstens ein Medium. Die geplanten Positionen, Textumfluss und Größenwahl erklärt <a href="Geplante-Mediengestaltung">Medien im Abschnitt</a>.</p>
<a name="1-repository-anlegen"></a><h2>1. Repository anlegen</h2>
<ol>
<li>Öffne das <a href="https://github.com/ploeffler/GhostWriter">GhostWriter-Repository</a> und wähle <strong>Use this template → Create a new repository</strong>.</li>
<li>Wähle einen Namen (z. B. <code>meine-buecher</code>) und <strong>Private</strong>: Ein Manuskript soll meist nicht öffentlich sein. (Ein Fork eines öffentlichen Repositorys ist immer öffentlich.)</li>
<li>Damit neue GhostWriter-Versionen automatisch ankommen, einmalig die Schritte unter <a href="Updates-%28Deutsch%29#eigenes-buch-anlegen">Updates → Eigenes Buch anlegen</a> erledigen.</li>
</ol>
<p>Dein Repository ist eine <strong>Bibliothek</strong>: Der Standard-Branch enthält das Programm, jedes Buch bekommt später einen eigenen Bereich (Branch <code>buch/&lt;kurztitel&gt;</code>). Du kannst also mehrere Bücher in einem Repository führen.</p>
<a name="2-chat-mit-github-verbinden"></a><h2>2. Chat mit GitHub verbinden</h2>
<p>Verbinde deinen Chat-Assistenten mit GitHub und gib nur dieses Repository frei. Wie das in den gängigen Apps geht, steht in <a href="Chat-Apps-%28Deutsch%29">Chat-Apps</a> und <a href="Verbindung-einrichten">Connector einrichten</a>. Ohne GitHub-Verbindung geht es auch: Der Assistent gibt die Dateien dann im Chat aus, und du überträgst sie selbst.</p>
<a name="3-ersten-chat-starten"></a><h2>3. Ersten Chat starten</h2>
<p>Öffne einen neuen Chat und schicke den Link zu deinem Repository, z. B. <code>https://github.com/&lt;du&gt;/meine-buecher</code>. Der Assistent liest <code>START.md</code>, sagt dir, was er in dieser Umgebung kann (GitHub lesen und schreiben, Internetrecherche), und zeigt das <strong>Bücherregal</strong>. Ohne GitHub-Verbindung hängst du <code>START.md</code> an oder kopierst den Startprompt daraus (<a href="Bedienung-und-Grunds%C3%A4tze#zum-startprompt">Grundsätze → Zum Startprompt</a>).</p>
<a name="4-neues-buch-anlegen"></a><h2>4. Neues Buch anlegen</h2>
<p>Klicke im Bücherregal auf <strong>Neues Buch</strong> (oder schreib <code>Neues Buch: &lt;Titel&gt;</code>). Gib den Arbeitstitel ein, optional Kurztitel und Autor; das Formular zeigt dir den Namen des neuen Bereichs und warnt, wenn er schon vergeben ist. Nach <strong>Anlegen</strong> hat das Buch seinen eigenen Branch. Bilder dazu: <a href="Ansichten-im-Chat">So sieht es aus</a>.</p>
<a name="5-einstiegsdialog-bis-zur-gliederung"></a><h2>5. Einstiegsdialog bis zur Gliederung</h2>
<p>Der Assistent führt dich durch die Fragen zu Thema, Ziel, Zielgruppe, Buchtyp, Sprache und Stil. Wo es feste Antwortmöglichkeiten gibt, erscheinen <strong>Auswahlkarten</strong> zum Anklicken; alles andere ist Gespräch. Gemeinsam entsteht die Gliederung: Kapitel, Abschnitte, ihre Ziele und Kurzbeschreibungen.</p>
<p>Bis du die Gliederung ausdrücklich freigibst, werden keine weiteren Buchdateien angelegt. Eine ausdrücklich beauftragte Sitzungssicherung wird getrennt vom Manuskript gespeichert. Danach überträgt der Assistent die Struktur in <strong>einem</strong> Commit; dabei fragt er auch, ob gespeicherte Änderungen künftig sofort übernommen werden sollen (einfacher, wenn du allein schreibst).</p>
<a name="6-am-buch-arbeiten"></a><h2>6. Am Buch arbeiten</h2>
<p>Die <strong>Projektübersicht</strong> zeigt alle Kapitel mit Status und Kosten; ein Klick öffnet die <strong>Kapitelansicht</strong> mit ihren Abschnitten, ein weiterer den <strong>Abschnitt</strong>.</p>
<p>Die Arbeit ist ein <a href="Schreiben-und-%C3%9Cberarbeiten">Erstellungskreislauf</a>: Du kannst jederzeit neue Ideen, Vorgaben und Material einbringen. Je nach Inhalt geht es zurück zu Recherche, Brainstorming oder Überarbeitung. Nach den Abschnittsfreigaben folgt die Prüfung und Freigabe des ganzen Kapitels; für weitere Kapitel wiederholt sich dieser <a href="Buchablauf">Kapitelkreis</a>.</p>
<ul>
<li><strong>Recherche:</strong> je Abschnitt („Recherche sofort“) oder für ein ganzes Kapitel (Lupe neben Ziel und Kurzbeschreibung). Ergebnisse kommen mit Quellen und als Vorschlag.</li>
<li><strong>Schreiben:</strong> Ein Abschnitt wird erst geschrieben, wenn du das Schreiben freigibst. Bereits freigegebener Text bleibt geschützt: vor einer Änderung die Abschnittsfreigabe ausdrücklich zurücknehmen und eine neue Schreibfreigabe erteilen.</li>
<li><strong>Vor- und Nachspann:</strong> Widmung, Vorwort, Prolog, Epilog, Nachwort, Glossar und Danksagung legst du bei Bedarf an (<code>Vor- und Nachspann</code> bzw. <code>Widmung</code>, <code>Glossar</code> …). Sie werden freigegeben wie Abschnitte; Widmung und Danksagung schreibst du selbst. Ins Glossar kommen Begriffe einzeln (<code>+ Begriff: Erklärung</code>), im Buch alphabetisch.</li>
<li><strong>KI-Angabe:</strong> Ob im Buch steht, wie du KI genutzt hast, legst du selbst fest (<code>KI-Angabe</code>). GhostWriter schlägt einen Satz aus den tatsächlichen Läufen vor. Bestätigst du den angezeigten Wortlaut eindeutig im Chat oder im Formular mit <strong>OK</strong>, speichert der Assistent ihn anschließend unverändert über <code>scripts/ai_disclosure.py set --text "…"</code> in <code>ghostwriter.yml</code> und committet die Änderung als <strong>KI-Angabe geändert</strong>. Erst dieser erfolgreiche Speicherschritt protokolliert die Bestätigung im Projekt; ein zusätzlicher Eintrag in <code>approvals.yml</code> ist nicht nötig. Ändern sich Modus oder Dienste-Nennung, muss der Wortlaut erneut bestätigt werden.</li>
<li><strong>Ausgabe:</strong> Wie Auflagen aussehen (Ränder, Schrift, Zeilenabstand, Kolumnentitel, Initialen, Formate, ISBN und Verlag im Impressum), stellst du im Formular <code>Ausgabe</code> ein; der nächste Probedruck zeigt es. Für den Druck gibt es dort auch das Profil deines Anbieters (KDP, BoD) und den <strong>Umschlag</strong> mit Rückenbreite, Beschnitt, Klappentext und ISBN-Strichcode; das EPUB bekommt dessen Vorderseite als Cover.</li>
<li><strong>Speichern und übernehmen:</strong> Jede Änderung wird zuerst gesammelt; mit <strong>Buchänderungen übernehmen</strong> steht sie im Buch (oder sofort, wenn du das eingeschaltet hast).</li>
<li><strong>Befehle</strong> gehen immer: <code>Start</code>, <code>Übersicht</code>, <code>Kapitel 3</code>, <code>Abschnitt 3.2</code>, <code>Neues Kapitel</code>, <code>Probedruck</code>, <code>Auflage</code>, <code>Hilfe</code>.</li>
</ul>
<a name="änderungspakete-schnüren-und-übernehmen"></a><h3>Änderungspakete schnüren und übernehmen</h3>
<p>Der <a href="Speichern-und-%C3%9Cbernehmen">grafische Speicherablauf</a> zeigt die zwei Wege und die Zustände <strong>vorbereitet</strong>, <strong>gespeichert</strong>, <strong>übernommen</strong> und <strong>inhaltlich freigegeben</strong>. Sie bedeuten jeweils etwas anderes.</p>
<p>Zusammengehörige Änderungen werden zu einem <strong>Änderungspaket</strong> gebündelt. „Schnüren“ heißt, die Ergebnisse zu ordnen und dauerhaft als gemeinsames Paket zu speichern. „Übernehmen“ heißt, das geprüfte Paket in den vorgesehenen Projektstand einzufügen. Technisch heißen diese Schritte Pull Request (PR) und Merge; in Chat-Ausgaben verwenden wir Änderungspaket und übernehmen.</p>
<p>Für Gesprächsarbeit schreibst du <strong>Session sichern</strong>: Recherche, Brainstorming, Entscheidungen, Entwürfe und offene Punkte werden mit einem Änderungsschritt je geändertem Themengebiet in einem gemeinsamen Paket gesichert. Nach Abschluss des Dialogs über offene Punkte eines Abschnitts geschieht diese Sicherung automatisch. <strong>Session laden</strong> liest den gesicherten Gesprächsstand; <strong>Session übernehmen</strong> prüft das Paket, analysiert bei Fehlern die Ursache, versucht eine sichere technische Reparatur und übernimmt nach erneuter erfolgreicher Prüfung. Ein offenes Paket ist bereits gespeichert, aber noch nicht übernommen. Weder Speichern noch Übernehmen erteilen eine Text- oder Kapitelfreigabe.</p>
<p>Mit <strong>Hilfe</strong>, <strong>Hilfe Befehle</strong>, <strong>Hilfe Änderungspakete</strong> und <strong>Hilfe Session</strong> bekommst du passende Befehle und Beispielprompts. <a href="Hilfe-und-Befehle">Befehlsübersicht und Begriffe</a> · <a href="Gespr%C3%A4ch-sichern">Sicherung und Übernahme im Detail</a>.</p>
<a name="7-freigeben"></a><h2>7. Freigeben</h2>
<ul>
<li><strong>Abschnitt freigeben</strong>, wenn der Text steht. Offene Marker zeigt die Bestätigung als Warnung; in eine Auflage kommt der Abschnitt erst, wenn keine mehr offen sind.</li>
<li><strong>Kapitel freigeben</strong>, wenn alle seine Abschnitte freigegeben sind und das Kapitel zusammengeführt ist (Status „bereit zur Freigabe“).</li>
</ul>
<p>Jede Freigabe ist eine eigene Bestätigung und wird protokolliert; zurücknehmen geht auch.</p>
<a name="8-probedruck"></a><h2>8. Probedruck</h2>
<p>Im Formular <strong>Neue Auflage</strong> (oder mit <code>Probedruck</code>) entsteht ein PDF des aktuellen Stands zum Lesen oder Weitergeben, mit allen Kapiteln, offenen Markern hervorgehoben und dem Vermerk „Probedruck“. Es ist keine Auflage und ändert nichts.</p>
<p>Enthalten ist der übernommene Buchstand. Noch offene Änderungen zuerst übernehmen, wenn sie im Probedruck erscheinen sollen.</p>
<a name="9-erste-auflage"></a><h2>9. Erste Auflage</h2>
<p>Sind die gewünschten Kapitel freigegeben, öffne <strong>Neue Auflage</strong>: Name, Erscheinungsdatum, Formate (PDF, Word, E-Book) und Release Notes. Mindestens ein Kapitel muss freigegeben sein; die enthaltenen Abschnitte müssen ebenfalls freigegeben und frei von offenen Markern sein. Offene Buchänderungen zuerst übernehmen.</p>
<p>Der Assistent zeigt die Release Notes zur Freigabe und bereitet ein eigenes Änderungspaket für die Auflage vor. Dessen Übernahme bestätigst du ausdrücklich, auch bei eingeschaltetem „sofort übernehmen“. Erst danach baut GitHub die Dateien und veröffentlicht das Release mit Tag. Ein fehlgeschlagener Aufbau ist noch keine fertige Auflage. Veröffentlichte Auflagen bleiben unverändert; Korrekturen kommen in die nächste. Den Gesamtweg zeigt der <a href="Buchablauf">Buchablauf</a>.</p>
<a name="10-später-weiterarbeiten"></a><h2>10. Später weiterarbeiten</h2>
<p>Den gesamten redaktionellen Kreislauf und die Git-Wege – einschließlich der Arbeit am PC mit oder ohne lokalem Clone – zeigt <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/BUCH-WORKFLOW.md" hreflang="de">Buchworkflow und Git-Wege (Repository, Deutsch)</a>.</p>
<ul>
<li><strong>Neuer Chat:</strong> In jedem Browser genügt der Link zu deinem Repository; ein Link auf ein Buch (<code>…/tree/buch/&lt;kurztitel&gt;</code>) öffnet direkt dessen Übersicht, ein Link auf eine Kapitel- oder Abschnittsdatei direkt diese Stelle. Lange Chats lieber neu beginnen; der gespeicherte Stand liegt im Repository.</li>
<li><strong>Client wechseln:</strong> Repository, ausgewähltes Buch und offene Änderungen gegen GitHub neu prüfen lassen. Ein alter Chat oder lokaler Stand ist kein Nachweis für den aktuellen Buchstand. Nicht gespeicherte Eingaben vor dem Wechsel sichern. Ein verbesserter automatischer Abgleich ist <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/WORKFLOW-MODEL.md#standabgleich-zwischen-clients-geplant" hreflang="de">geplant (Repository, Deutsch)</a>.</li>
<li><strong>Weitere Bücher:</strong> jederzeit über <strong>Neues Buch</strong> im Bücherregal.</li>
<li><strong>Profil:</strong> Mit dem Befehl <code>Profil</code> hältst du fest, mit welchem Git-Benutzer der Assistent committet, welcher Autorenname vorbelegt ist und wie deine Standard-Erzählstimme klingt. Daraus entsteht ein Skill, den Claude beim nächsten Öffnen des Repositorys von selbst lädt; im Repository ändert er nur <code>assistant.yml</code> und <code>.claude/skills/</code> (<a href="Chat-Apps-%28Deutsch%29#automatisch-geladene-hinweise-136">Chat-Apps</a>).</li>
<li><strong>Updates:</strong> kommen automatisch, ändern nur Programmdateien und nie dein Buch (<a href="Updates-%28Deutsch%29">Updates</a>).</li>
<li><strong>Schon ein Buch aus v0.5?</strong> Es läuft unverändert weiter. Wer mehrere Bücher möchte, wandelt das Repository einmal in eine Bibliothek um (<a href="Updates-%28Deutsch%29#von-v05-auf-v06">Updates → Von v0.5 auf v0.6</a>).</li>
</ul>



