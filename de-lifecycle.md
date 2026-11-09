<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke-dark.svg"><img src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/assets/logo-wortmarke.svg" alt="GhostWriter" width="240"></picture>

[Deutsch](de-lifecycle) · [English](en-lifecycle) · [Website mit Suche](https://ploeffler.github.io/GhostWriter/documentation/de/lifecycle.html)

**Programmversion 0.6.0**

<a name="buchablauf-vom-neuen-buch-zur-fertigen-auflage"></a><h1>Buchablauf: vom neuen Buch zur fertigen Auflage</h1>
<p>Deutsch · <a href="en-lifecycle" hreflang="en" lang="en">English</a></p>
<p><a href="de-guide">Anleitung</a> · <strong>Buchablauf</strong> · <a href="de-writing">Erstellungskreislauf</a> · <a href="de-saving">Speichern und Übernehmen</a></p>
<p>Du richtest das Buch einmal ein. Danach wiederholt sich die Arbeit Kapitel für Kapitel: Abschnitte erstellen, das Kapitel zusammenführen und prüfen, das Kapitel freigeben. Aus dem gewünschten freigegebenen Buchstand entsteht auf deinen ausdrücklichen Wunsch eine Auflage.</p>
<p><img alt="Buchablauf mit rundem Kapitelkreislauf von der Buchanlage bis zur veröffentlichten Auflage" src="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/buchkreislauf-de.png"/></p>
<p><a href="https://raw.githubusercontent.com/ploeffler/GhostWriter/main/docs/bilder/ablaeufe/buchkreislauf-de.svg">Grafik als skalierbares SVG öffnen</a></p>
<a name="einmal-einrichten"></a><h2>Einmal einrichten</h2>
<p>Mit <strong>Neues Buch</strong> legst du einen eigenen Buchbereich an. Arbeitstitel, optional Kurztitel und Autor werden gespeichert; das Buch ist <strong>im Aufbau</strong>. Im anschließenden Gespräch klärst du Thema, Ziel, Zielgruppe, Stil und die Gliederung mit Kapiteln und Abschnitten. Weitere Buchdateien entstehen erst nach deiner ausdrücklichen Freigabe der vollständigen Struktur. Eine getrennte <a href="de-sessions">Gesprächssicherung</a> bleibt möglich.</p>
<p>Nach der Strukturfreigabe wird die Gliederung als gemeinsames Änderungspaket gespeichert und übernommen. Kapitel und Abschnitte starten als <strong>geplant</strong> (<code>planned</code>). Speichern, Übernehmen und inhaltliches Freigeben sind <a href="de-saving">verschiedene Entscheidungen</a>.</p>
<a name="kapitel-für-kapitel-im-kreis-arbeiten"></a><h2>Kapitel für Kapitel im Kreis arbeiten</h2>
<ol>
<li><strong>Abschnitte erstellen:</strong> Das Kapitel ist <strong>in Bearbeitung</strong> (<code>in_progress</code>). Für jeden Abschnitt durchläufst du den eigenen <a href="de-writing">Erstellungskreislauf</a>, bei Bedarf mehrfach. Dessen Details werden hier nicht wiederholt.</li>
<li><strong>Kapitel zusammenführen und prüfen:</strong> Sobald alle Abschnitte freigegeben sind, ist das Kapitel <strong>bereit zum Zusammenführen</strong> (<code>ready_for_assembly</code>). Es folgen <strong>Zusammenführen</strong> (<code>assembly</code>), <strong>Durchsicht</strong> (<code>review</code>) und <strong>bereit zur Freigabe</strong> (<code>ready_for_approval</code>). Die Prüfung umfasst das ganze Kapitel, Übergänge und Zusammenhänge.</li>
<li><strong>Kapitel ausdrücklich freigeben:</strong> Du bestätigst die zusammengeführte Fassung; das Kapitel ist <strong>freigegeben</strong> (<code>approved</code>). Für das nächste Kapitel geht es erneut durch denselben Kreis. Du musst die Kapitel dabei nicht in ihrer späteren Lesereihenfolge bearbeiten.</li>
</ol>
<p>Ergeben sich bei der Kapitelprüfung Änderungswünsche, kehrst du zur betroffenen Arbeit zurück. Bereits freigegebene Abschnittstexte brauchen vor einer Änderung eine ausdrückliche Freigaberücknahme und danach eine neue Schreibfreigabe. Betroffene Kapitel-Freigaben und Strukturänderungen sind ebenfalls nach den <a href="https://github.com/ploeffler/GhostWriter/blob/main/docs/WORKFLOW-MODEL.md" hreflang="de">Workflow-Regeln (Repository, Deutsch)</a> zu behandeln; eine Prüfung erteilt keine automatische Freigabe.</p>
<a name="aus-dem-kapitelkreis-zur-auflage"></a><h2>Aus dem Kapitelkreis zur Auflage</h2>
<p>Eine Auflage braucht mindestens ein freigegebenes Kapitel. Die enthaltenen Abschnitte müssen freigegeben sein; offene Marker, auch in Quellen, verhindern die Veröffentlichung. Offene Buchänderungen musst du zuerst übernehmen, damit sie in die Auflage eingehen.</p>
<p>Nach <strong>Neue Auflage</strong> werden die Voraussetzungen geprüft und die Release Notes zur Freigabe gezeigt. Die vorbereitete Auflage bekommt ein eigenes Änderungspaket. Dessen Übernahme bestätigst du ausdrücklich, auch wenn gewöhnliche Buchänderungen sofort übernommen werden dürfen. Erst danach erzeugt GitHub die gewählten Ausgabedateien und veröffentlicht Tag und Release. Ein laufender oder fehlgeschlagener Aufbau ist noch keine fertige Auflage.</p>
<p>Eine <strong>veröffentlichte Auflage</strong> bleibt unverändert. Korrekturen werden am Arbeitsstand gesammelt; betroffene Freigaben werden zuvor ausdrücklich zurückgenommen. Eine spätere Auflage durchläuft ihre eigene Vorbereitung und Bestätigung.</p>
<p>Ein <strong>Probedruck</strong> ist dagegen jederzeit auf Wunsch möglich: ein gekennzeichnetes PDF des übernommenen Buchstands, auch mit unfertigen Texten und offenen Markern. Er veröffentlicht keine Auflage und erteilt keine Freigabe. Noch offene Änderungen müssen zuerst übernommen werden, wenn sie im Probedruck erscheinen sollen.</p>
<hr/>



---

Entwickelt mit Unterstützung von Claude (Anthropic)<br>
Entwickelt mit Unterstützung von Codex (OpenAI)
