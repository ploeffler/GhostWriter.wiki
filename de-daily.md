<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-daily) · [English](en-daily) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/daily.html)

**Programmversion 0.6.0**

<a name="tägliche-github-übersicht"></a><h1>Tägliche GitHub-Übersicht</h1>
<p><a href="en-daily" hreflang="en" lang="en">English</a> · Deutsch</p>
<p>Die Action <strong>GhostWriter aktualisieren</strong> ergänzt ihre bestehende Actions-Zusammenfassung um eine Übersicht der letzten 24 Stunden.</p>
<a name="buchinhalte"></a><h2>Buchinhalte</h2>
<p>Pro erkanntem Buch-Branch werden Inhalts-Commits und unterschiedliche geänderte Inhaltsdateien gezählt. Berücksichtigt werden ausschließlich die im Manifest als Buchbestand geführten Manuskriptbereiche:</p>
<ul>
<li><code>chapters/</code></li>
<li><code>matter/</code></li>
<li><code>cover/</code></li>
<li><code>characters/</code></li>
<li><code>story/</code></li>
<li><code>research/</code></li>
</ul>
<p>Programmdateien, GhostWriter-Update-Metadaten, Konfigurationen und reine Statusänderungen werden nicht gezählt. In Abschnittsdateien werden dafür Verwaltungsfelder einschließlich <code>approvals</code> aus dem YAML-Vorspann ausgeblendet; in Kapitelübersichten die Statusspalte und der Bereich „Kapitelstatus“. Änderungen am Manuskript, an Absatztrennungen und an inhaltlichen Übersichtsangaben bleiben zählbar. Bücher ohne Inhaltsänderungen erscheinen nicht in der Tabelle.</p>
<a name="pull-requests"></a><h2>Pull Requests</h2>
<p>Die Übersicht zeigt Pull Requests im Hauptrepository <code>ploeffler/GhostWriter</code>, die innerhalb der letzten 24 Stunden aktualisiert wurden, mit ihrem aktuellen Status und einem direkten Link. Das Hauptrepository wird aus <code>upstream.repo</code> des Manifests bestimmt. Zusätzlich werden alle offenen PRs unabhängig von ihrem Alter mit anstehenden Reviews, angeforderten Änderungen, Konflikten und auffälligen Prüfungen angezeigt. Unbekannte Detailstände werden als unbekannt bezeichnet; eine mögliche Übernahme bleibt eine ausdrückliche Entscheidung. Die Abfrage nutzt die GitHub-API; sie benötigt kein zusätzliches Secret.</p>
<a name="update-status"></a><h2>Update-Status</h2>
<p>Der Bericht zeigt das Ergebnis des aktuellen Update-Schritts sowie eine Limitpause (bei manuellen Läufen als Warnung). Offene Fehler-/Pausen-Issues und fehlgeschlagene oder abgebrochene Update-Läufe der letzten 24 Stunden werden verlinkt. Diese Daten stammen aus dem jeweiligen Buch-Repository, die PR-Übersicht aus dem Hauptrepository. Fehlende API-Daten bleiben ausdrücklich unbekannt.</p>
<a name="betrieb"></a><h2>Betrieb</h2>
<p>Die Ergänzung läuft als letzter Schritt im vorhandenen Workflow. Es gibt keinen zweiten Zeitplan und keinen eigenen E-Mail-Versand. Der geplante tägliche Lauf veröffentlicht zusätzlich höchstens einen Issue-Kommentar pro UTC-Tag mit dem vollständigen Bericht einschließlich der Update-Ergebnisse je Branch. Die Ergebnisse stehen unter <strong>Actions → GhostWriter aktualisieren → Summary</strong>. Ist die PR-Abfrage vorübergehend nicht erreichbar, wird dies in der Übersicht ausgewiesen; der Update-Lauf selbst wird dadurch nicht beeinträchtigt.</p>
<a name="tagesbericht-erhalten"></a><h2>Tagesbericht erhalten</h2>
<p>Beim ersten Versand wird im jeweiligen Repository einmalig das Issue <strong>„GhostWriter: täglicher Update-Bericht“</strong> angelegt. Jeder Tageskommentar enthält den vollständigen Bericht und erwähnt den Empfänger mit <code>@Benutzername</code>. Standard ist der GitHub-Akteur des geplanten Workflows (<code>github.actor</code>), also der für die Zeitplanung verantwortliche Benutzer. Optional kann die Repository-Variable <code>GHOSTWRITER_REPORT_RECIPIENT</code> einen festen GitHub-Benutzernamen vorgeben. Für Organisations-Repositories ebenfalls einen Benutzer wählen, nicht die Organisation.</p>
<p>Der Empfänger aktiviert in seinen persönlichen GitHub-Benachrichtigungseinstellungen E-Mail für Erwähnungen beziehungsweise abonnierte Vorgänge und abonniert bei Bedarf das Berichts-Issue mit <strong>Subscribe</strong>. GitHub verschickt dann die Kommentarbenachrichtigung; GhostWriter benötigt weder SMTP noch zusätzliche Secrets und kann eine E-Mail bei deaktivierten Benachrichtigungen nicht erzwingen. Andere abonnierte Benutzer können ebenfalls benachrichtigt werden. Die erstmalige Issue-Erstellung kann zusätzlich eine Benachrichtigung an Beobachter auslösen.</p>
<p>Wiederholte Läufe am selben UTC-Tag erzeugen keinen weiteren Kommentar und ändern den bestehenden nicht. Die bestehende Workflow-Sperre verhindert parallele Zustellungen. Schließen des Berichts-Issues pausiert den Versand; Wiederöffnen aktiviert ihn wieder. Das Issue wird anhand einer festen unsichtbaren Kennung gefunden; sein Titel darf geändert werden, die Kennung im Text muss erhalten bleiben.</p>
<p>Manuelle Update-Läufe versenden standardmäßig nichts. Mit <strong>„Vollständigen Tagesbericht als Issue-Kommentar zustellen“</strong> kann der Bericht ausdrücklich auch manuell angefordert werden; die Tagesbegrenzung gilt weiterhin. Probeläufe (<code>dry_run</code>) versenden nie. Ein Versandfehler lässt das Update-Ergebnis unverändert und wird in der Actions-Zusammenfassung gemeldet. Überschreitet ein Bericht die Kommentargrößengrenze, bleibt er vollständig in der Actions-Zusammenfassung; er wird nicht gekürzt oder auf mehrere Kommentare verteilt.</p>
<p>Für wenig E-Mails können die normalen Actions-Benachrichtigungen auf Fehler beschränkt und andere unerwünschte Repository-Abonnements reduziert werden. GhostWriter verändert persönliche GitHub-Einstellungen nicht. Die Verbindung braucht im Workflow weiterhin <code>issues: write</code>; zusätzliche Rechte sind nicht nötig.</p>
<a name="sprache-des-berichts"></a><h2>Sprache des Berichts</h2>
<p>Die Sprachwahl für geplante Berichte lautet: Repository-Variable <code>GHOSTWRITER_INTERFACE_LANGUAGE</code> → optionale Buch-Einstellung <code>interface.language</code> → <code>assistant.yml: interface_language</code> vom Standard-Branch → Deutsch. <code>en</code> wählt Englisch; Sprachvarianten wie <code>en-GB</code> werden auf die Basissprache abgebildet. Die Manuskriptsprache <code>project.language</code> beeinflusst diese Auswahl nicht. Für einen lokalen Aufruf: <code>python scripts/daily_summary.py --language en</code>.</p>
<p>Überschriften, Beschriftungen, Entscheidungen und Zustellmeldungen des Tagesberichts sind übersetzt. Titel, Branch-Namen und Nutzdaten bleiben unverändert. Die zuvor erzeugten Detailmeldungen des Update- und Limitskripts können weiterhin deutsch sein; grafische Vorlagen und erzeugte Chat-Ansichten werden gesondert migriert.</p>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
