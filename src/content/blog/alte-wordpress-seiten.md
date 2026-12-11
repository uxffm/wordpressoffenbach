---
title: 'WordPress in Rente schicken, ohne die Website zu verlieren'
description: 'Alte WordPress-Seiten stilllegen, Inhalte behalten: Wie ein Dozent 18 Installationen mit dem Open-Source-Tool wp-static-archive in schlanke statische Archive verwandelt hat.'
date: 2026-12-11
---

**Ein Hochschuldozent aus Schweden hat 18 alte WordPress-Installationen stillgelegt, ihre Websites aber vollständig erhalten – und das Werkzeug dafür als Open Source veröffentlicht.** Das Projekt heißt [wp-static-archive](https://github.com/ulfben/wp-static-archive), steht unter MIT-Lizenz und wurde Anfang Dezember 2026 im Subreddit r/Wordpress vorgestellt.

## Achtzehn Jahre Geschichte, achtzehn Baustellen

Der Entwickler unterrichtet Spieleentwicklung an einer schwedischen Universität. Seit 2008 veröffentlicht seine Hochschule jedes Jahr eine eigene Website zu studentischen Spielen, Konferenzen und Ausstellungen – darunter die Gotland Game Awards und die Gotland Game Conference.

Bearbeitet wird keine dieser Seiten mehr. Trotzdem liefen 18 einzelne WordPress-Installationen weiter, jeweils mit Datenbank, Theme und längst verwaisten Plugins. Für Inhalte, die sich nie wieder ändern, ist das ein unverhältnismäßiger Wartungsaufwand – und ein Sicherheitsrisiko obendrein. Die Lösung: WordPress abschalten, die Website aber als statisches HTML unter den alten Adressen weiterbetreiben.

## Mehr als ein wget-Abzug

wp-static-archive ist ein Kommandozeilenwerkzeug, das deutlich weiter geht als ein simples Spiegeln der Seite. Es soll aus einer WordPress-Installation ein reproduzierbares, überprüfbares statisches Archiv machen. Zu den Funktionen zählen:

- **Vollständiger Export:** veröffentlichte Beiträge, Seiten, Kommentare und Medien, mit den ursprünglichen URLs und Permalinks.
- **Geschützte Inhalte:** passwortgeschützte Beiträge werden entweder ausgelassen oder per HTTP-Authentifizierung weiter abgesichert.
- **Weiterleitungen:** bestehende Redirects und alte Query-String-URLs bleiben erreichbar.
- **Reparaturen:** defekte Links, Flash-Player, Galerie-Plugins und kaputte Einbettungen werden ersetzt.
- **Sicherheitsprüfung:** potenziell heikle Dateien wie Datenbank-Dumps oder Backups werden zur Durchsicht markiert.
- **Abgleich:** das Archiv wird mit der Original-Installation verglichen, um fehlende Seiten, Texte, Kommentare und Dateien aufzuspüren.
- **Vorschau und Rollback:** private Testversionen lassen sich vor der Veröffentlichung prüfen; die Bereitstellung auf nginx inklusive Rücknahme ist automatisiert.
- **Wayback Machine:** optional werden die Archive beim Internet Archive eingereicht.

Um Inhalte zu finden, verlässt sich das Tool nicht allein aufs Crawlen. Es fragt über WP-CLI alle veröffentlichten Inhalte ab, also auch nirgends verlinkte Seiten, eigene Beitragstypen, Kategorien und Schlagwörter. Anlass war ein Event-Plugin, das Seiten veröffentlicht hatte, auf die kein Link zeigte.

### Bewusst für KI-Agenten gebaut

Ungewöhnlich ist der Ansatz: Das Werkzeug ist ausdrücklich darauf ausgelegt, zusammen mit Coding-Agenten bedient zu werden. Jede alte Website hat ihre Eigenheiten, die Archivierung ist ein Kreislauf aus Bauen, Prüfen, Fehler finden und Beheben. Strukturierte Berichte, reproduzierbare Builds und seitenspezifische Fix-Listen sollen es einem Agenten ermöglichen, die mühsame Detailarbeit zu übernehmen. Endabnahme und Deployment bleiben beim Menschen.

Entscheidend ist dabei: Korrekturen werden nicht händisch ins erzeugte HTML geschrieben. Sie landen als Regeln in der Fix-Liste der jeweiligen Site und werden bei jedem neuen Build automatisch angewendet. Was sich für mehrere Sites bewährt, kann zur wiederverwendbaren Optimierungsregel werden.

<figure class="ablaufgrafik">
<p class="ablaufgrafik__titel">Korrekturen sind Regeln, kein Handpatch: jeder Build wendet sie neu an</p>
<svg viewBox="0 0 780 440" role="img" aria-labelledby="ag-t ag-d" xmlns="http://www.w3.org/2000/svg">
<title id="ag-t">Archivierungsablauf mit wp-static-archive</title>
<desc id="ag-d">Original-Site, Export per WP-CLI und wget, dann eine Agent-Schleife aus Build mit Fix-Liste, Prüfbericht und Regel ergänzen, bis keine Lücken mehr bestehen. Danach prüft ein Mensch die private Vorschau, gibt frei und veröffentlicht statisch über nginx. Rollback zur Original-Site ist jederzeit möglich.</desc>
<defs><marker id="ag-p" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#101828"/></marker></defs>
<g font-family="inherit" fill="#101828">
<rect x="390" y="34" width="380" height="216" fill="#eceef1" stroke="#101828" stroke-opacity=".25"/>
<text x="404" y="26" font-size="13" font-weight="700">Agent-Schleife: so oft wie nötig</text>
<rect x="190" y="306" width="580" height="104" fill="#eceef1" stroke="#101828" stroke-opacity=".25"/>
<text x="190" y="432" font-size="13" font-weight="700">Mensch: prüft, gibt frei, veröffentlicht</text>
<g text-anchor="middle">
<rect x="10" y="64" width="160" height="56" fill="#fff" stroke="#101828" stroke-width="2"/><text x="90" y="88" font-size="15" font-weight="700">Original-Site</text><text x="90" y="107" font-size="12">bleibt unverändert</text>
<rect x="210" y="64" width="160" height="56" fill="#fff" stroke="#101828" stroke-width="2"/><text x="290" y="88" font-size="15" font-weight="700">Export</text><text x="290" y="107" font-size="12">WP-CLI + wget</text>
<rect x="410" y="64" width="160" height="56" fill="#fff" stroke="#101828" stroke-width="2"/><text x="490" y="88" font-size="15" font-weight="700">Build</text><text x="490" y="107" font-size="12">wendet Fix-Liste an</text>
<rect x="600" y="64" width="160" height="56" fill="#fff" stroke="#101828" stroke-width="2"/><text x="680" y="88" font-size="15" font-weight="700">Prüfbericht</text><text x="680" y="107" font-size="12">prüft auf Lücken</text>
<rect x="410" y="176" width="160" height="56" fill="#f5d90a" stroke="#101828" stroke-width="2"/><text x="490" y="200" font-size="15" font-weight="700">Regel ergänzen</text><text x="490" y="219" font-size="12">nie direkt im HTML</text>
<rect x="600" y="330" width="160" height="56" fill="#fff" stroke="#101828" stroke-width="2"/><text x="680" y="354" font-size="15" font-weight="700">Vorschau prüfen</text><text x="680" y="373" font-size="12">privater Kandidat</text>
<rect x="410" y="330" width="160" height="56" fill="#fff" stroke="#101828" stroke-width="2"/><text x="490" y="354" font-size="15" font-weight="700">Freigabe</text><text x="490" y="373" font-size="12">Mensch entscheidet</text>
<rect x="210" y="330" width="160" height="56" fill="#2a34d8" stroke="#101828" stroke-width="2"/><text x="290" y="354" font-size="15" font-weight="700" fill="#fff">Deployment</text><text x="290" y="373" font-size="12" fill="#fff">statisch über nginx</text>
</g>
<g stroke="#101828" stroke-width="1.6" fill="none" marker-end="url(#ag-p)">
<path d="M170 92H206"/><path d="M370 92H406"/><path d="M570 92H596"/>
<path d="M650 120V204H574"/><path d="M490 176V124"/>
<path d="M720 120V326"/>
<path d="M600 358H574"/><path d="M410 358H374"/>
<path d="M210 358H90V124" stroke-dasharray="5 4"/>
</g>
<g font-size="12">
<text x="656" y="160">Lücken</text>
<text x="498" y="154">neuer Build</text>
<text x="728" y="290">sauber</text>
<text x="98" y="240">Rollback jederzeit</text>
</g>
</g>
</svg>
<figcaption>Archivierungsablauf · Agent-Schleife und menschliche Freigabe</figcaption>
</figure>

Der Agent dreht die Schleife aus Bauen, Prüfen und Regel-Ergänzen so lange, bis der Prüfbericht keine Lücken mehr zeigt. Erst dann prüft ein Mensch die private Vorschau und gibt das Deployment frei; da das Original unangetastet bleibt, ist der Rückweg jederzeit offen.

## Was längst kaputt war

Beim Archivieren zeigte sich, wie viel von den alten Seiten schon seit Jahren nicht mehr funktionierte. Lageplankarten blieben leer, Schriften luden nicht, Flash-Videos waren unabspielbar, und manche Seiten riefen Dienste auf, die es seit Langem nicht mehr gibt.

Statt diesen Zustand originalgetreu zu konservieren, ersetzt das Tool die defekten Teile durch einfachere, langlebigere Lösungen:

- Flash-Videos wurden zu nativem HTML-Video, inklusive Umwandlung von FLV nach MP4.
- Nicht mehr funktionierende Google-Maps-Einbettungen wurden durch OpenStreetMap ersetzt.
- Schriften werden nun lokal ausgeliefert.
- Veraltete Galerie-Plugins wichen einem kleinen eingebauten Bildbetrachter.

In vielen Fällen war die neue Variante nach Aussage des Entwicklers die erste seit Jahren, die überhaupt funktionierte.

### Die Zahlen

| Kennzahl (alle 18 Sites) | Vorher | Nachher |
| --- | --- | --- |
| Code und Markup der Startseiten | 11,5 MB | unter 3 MB |
| JavaScript-Dateien der Startseiten | 216 | 19 |
| Seiten, die noch jQuery brauchen | – | 10 von 818 |
| Seiten, die fremdes JavaScript laden | – | 0 |

Die Ergebnisse lassen sich live ansehen, etwa die Award-Seite von [2008](https://gotlandgameawards.se/gga08/), die Konferenzseiten von [2011](https://gotlandgameconference.com/2011/) mit damals modischem Horizontal-Scrolling und von [2022](https://gotlandgameconference.com/2022/) im Standard-Theme Twenty Twenty. Alle laufen als statische Dateien unter ihren ursprünglichen Adressen, ohne PHP und ohne WordPress.

## Betrieb und Grenzen

Das Tool läuft direkt auf dem Linux-Server und braucht Shell-Zugriff auf die Original-Installation. Container, Hintergrunddienste oder zusätzliche Web-Anwendungen sind nicht nötig. Das Bauen des Archivs ist vom Webserver unabhängig, das automatische Deployment unterstützt bislang nur nginx.

Das Archiv selbst besteht nur aus HTML, CSS, JavaScript und Mediendateien und lässt sich mit jedem Webserver ausliefern, auch mit Apache. Weiterleitungen, alte Query-String-URLs und Zugriffsbeschränkungen beschreibt das Tool serverunabhängig in einer Datei namens `routes.json`. Wer Apache nutzt, muss diese Regeln vorerst selbst umsetzen; für einen Apache-Adapter hat der Entwickler ein [Issue](https://github.com/ulfben/wp-static-archive/issues/1) eröffnet und wünscht sich Beiträge.

Die Original-Installation wird nicht verändert. Beim Deployment wird lediglich nginx so umkonfiguriert, dass es die statischen Dateien statt WordPress ausliefert. Wer die alte Seite zurückholen will, startet PHP und Datenbank wieder und stellt nginx zurück. Der Entwickler rät allerdings, ungenutzte Installationen nicht im Web-Root liegen zu lassen, sondern Dateien und Datenbank offline zu sichern.

Klar abgegrenzt ist der Einsatzzweck: Das Tool ist für Websites gedacht, die nicht mehr gepflegt werden. Alles, was serverseitig ausgeführt wird, etwa ein Kontaktformular, funktioniert im Archiv nicht mehr. Hier entscheidet der Betreiber, ob er es entfernt, durch einen Mail-Link oder einen externen Formulardienst ersetzt, und legt diese Umwandlung in der Fix-Liste ab.

## Wie die Community reagiert

Der Beitrag kam in r/Wordpress auf rund 170 Upvotes, die Reaktionen waren überwiegend positiv. Mehrere Nutzer schrieben, sie hätten genau so ein Werkzeug kürzlich für Kunden gebraucht. Besonders die automatische Umwandlung alter Flash-Videos fand Anklang.

Aus der Diskussion ergaben sich auch konkrete Anregungen:

- **Zugriffslogs auswerten:** Ein Nutzer schlug vor, das Archiv mit URLs abzugleichen, die in den alten Server-Logs noch aufgerufen wurden. So ließen sich extern verlinkte Adressen finden, die weder Crawler noch WP-CLI entdecken. Der Entwickler will das als zusätzlichen Prüfschritt aufnehmen.
- **Lizenzfrage:** Ein Kommentator fragte, warum MIT statt GPL. Der Entwickler wies darauf hin, dass selbst die GPLv3 einen kommerziellen Archivierungsdienst nicht zur Veröffentlichung von Änderungen zwingen würde, solange die Software nur auf dem eigenen Server läuft. Dafür wäre die AGPL die passende Wahl.
- **Simply Static:** Auf die Frage nach dem bekannten Export-Plugin erklärte der Entwickler, er habe die alten Installationen bewusst nicht anfassen wollen. Zudem sei der HTML-Export der leichte Teil gewesen; die eigentliche Arbeit stecke in den Reparaturen danach. Für eine einzelne, halbwegs aktuelle Seite sei Simply Static aber wohl die einfachere Wahl.
- **Offene Fragen:** Ungeklärt blieb zunächst, ob das Tool mit Multisite-Installationen funktioniert und was man ohne Shell-Zugriff beim Hoster tun kann.

Transparent ist der Entwickler auch beim Thema KI: Das Werkzeug entstand nach eigenen Angaben mit umfangreicher Hilfe von Coding-Agenten, gesteuert durch menschliche Architekturentscheidungen, Code-Reviews und automatisierte Tests gegen die 18 Produktiv-Sites. Den Reddit-Beitrag selbst half ChatGPT zu formulieren.

## Fazit

wp-static-archive zeigt, wie man das Erbe vergessener WordPress-Seiten bewahrt, ohne deren Technik ewig mitzuschleppen. Der Clou liegt weniger im Export als in den reproduzierbaren Reparaturen: Aus kaputten Altseiten werden schlanke, unabhängige Archive, die oft besser funktionieren als das Original zuletzt.

Noch ist das Projekt jung. Es läuft produktiv auf den 18 Sites der Hochschule, doch der Entwickler rechnet damit, dass jede neue Website eigene Anpassungen braucht. Wer eine alte WordPress-Installation hat, die er nicht noch ein Jahrzehnt warten möchte, ist ausdrücklich eingeladen, es auszuprobieren und Rückmeldung zu geben.
