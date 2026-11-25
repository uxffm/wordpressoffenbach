---
title: 'WordPress Sicherheit 2026: Was ein Scan von 9,9 Millionen WordPress-Websites verrät'
description: 'Offene Benutzernamen, alte PHP-Versionen, vergessene debug.log: Ein Scan von 9,9 Millionen WordPress-Websites zeigt die häufigsten Sicherheitsprobleme. Mit Checkliste zum Absichern.'
date: 2026-11-25
---

Mehr als jede dritte WordPress-Website verrät ihre Benutzernamen, und rund 39 % der WordPress-Seiten mit sichtbarer PHP-Version laufen auf einem veralteten PHP. Das zeigt eine neue Auswertung zur WordPress Sicherheit, die im November 2026 auf Reddit vorgestellt wurde.

Der Betreiber des Projekts TLDWP hat 37.518.110 Root-Domains gescannt und dabei 9.939.667 WordPress-Websites gefunden. Geprüft wurden nur öffentlich erreichbare URLs, ohne eine Sicherheitslücke aktiv auszunutzen. Die Zahlen sind laut Autor eine Untergrenze, weil viele Firewalls (WAF) und Hosting-Setups einige Prüfungen blockieren.

In diesem Artikel erfährst du, welche Sicherheitsprobleme bei WordPress am häufigsten auftreten, wie gefährlich sie sind und wie du deine WordPress-Website mit wenigen Schritten absicherst.

## WordPress Sicherheit in Zahlen: die wichtigsten Ergebnisse

Die offenen Benutzernamen und XML-RPC sind weit verbreitet, während offene Dateien wie phpinfo, debug.log oder install.php seltener vorkommen, dafür aber oft schwerer wiegen. Hinzu kommt die PHP-Version: 39,3 % der WordPress-Websites, die sie anzeigen, nutzen ein PHP ohne Sicherheitsupdates.

## Die größten WordPress-Sicherheitsrisiken im Detail

Nicht jede offene Datei ist sofort eine Sicherheitslücke. Viele Funde sind aber Hinweise, die einem Angreifer die Arbeit deutlich erleichtern.

### Offene phpinfo-Datei (info.php)

Eine vergessene `info.php` oder `phpinfo.php` zeigt die komplette PHP-Konfiguration des Servers. Darin steht oft auch die echte Server-IP. Wer seine WordPress-Website hinter Cloudflare oder einem anderen Proxy versteckt, verliert damit den Schutz: Angreifer können den Server direkt ansprechen und die Firewall umgehen.

### debug.log und error_log

Eine öffentliche `debug.log` entsteht meist, wenn `WP_DEBUG_LOG` im Live-Betrieb aktiv bleibt. Standardmäßig liegt die Datei in `wp-content` und ist damit über den Browser abrufbar. Solche Logdateien können Pfade, Plugin-Namen, Datenbankfehler und manchmal sensible Daten enthalten.

### Verzeichnislisting (Directory Listing)

Ist das Verzeichnislisting aktiv, sieht jeder Besucher alle Dateien eines Ordners, etwa in `wp-content`, `staging` oder `test`. Dort liegen oft Backups, Exporte oder Zugangsdaten. Das ist ein Problem für die WordPress Sicherheit und für den Datenschutz zugleich.

### Erreichbare install.php

In 1.406 Fällen war die WordPress-Installation über `install.php` noch offen. Laut Autor wurde dabei mehr als nur der Statuscode geprüft. Wer eine nicht abgeschlossene Installation übernimmt, kann eigenen Code auf dem Server ausführen (Remote Code Execution, RCE).

### Öffentliche Benutzernamen und XML-RPC

Über die REST API (`/wp-json/wp/v2/users`) oder die Autorenarchive (`?author=1`) lassen sich bei 37 % der WordPress-Seiten Benutzernamen auslesen. Damit fehlt einem Angreifer bei einer Brute-Force-Attacke nur noch das Passwort. Ist zusätzlich die `xmlrpc.php` aktiv, kann er viele Login-Versuche bündeln, weil XML-RPC oft schwächer geschützt ist als `/wp-login.php`.

### Veraltete PHP-Version

Von 2.056.145 WordPress-Websites, die ihre PHP-Version verraten, laufen 807.150 (39,3 %) auf einer PHP-Version ohne Sicherheitsupdates (End of Life). Neue Sicherheitslücken in PHP werden dort nicht mehr geschlossen.

## REST API abschalten? Was die Community dazu sagt

In der Diskussion forderten mehrere Nutzer, WordPress solle die REST API standardmäßig schließen. Ein Gegenargument ist ebenso wichtig: Der Block-Editor (Gutenberg) und jedes Headless-Setup brauchen die REST API. Ein pauschales Abschalten würde viele WordPress-Websites unbrauchbar machen.

Auch bei den Benutzernamen gibt es Widerspruch. Das WordPress-Projekt behandelt Benutzernamen bewusst als öffentlich, und Username-Enumeration zählt nicht zum Bug-Bounty-Programm. Die 37 % messen also vor allem den Standard, keinen Konfigurationsfehler. Entscheidend ist, dass der Benutzername nie das Einzige ist, was zwischen Angreifer und wp-admin steht.

Ein weiterer Hinweis aus der Community: Eine offene Datei ist eine Angriffsfläche, aber noch keine bestätigte Sicherheitslücke. Ein aktives XML-RPC ist nicht automatisch verwundbar. Gefährlich wird es, wenn mehrere Schwächen zusammenkommen.

## Checkliste: So härtest du deine WordPress-Website

Die meisten Funde sind keine Fehler in WordPress selbst, sondern mangelnde Sicherheitshygiene beim Deployment. Mit dieser Checkliste schließt du die häufigsten Lücken.

- [ ] WordPress-Core, Themes und Plugins aktuell halten; ungenutzte Plugins löschen.
- [ ] Server aktuell halten: eine unterstützte PHP-Version, aktuelles Nginx oder Apache.
- [ ] Eine Firewall vor die WordPress-Website schalten, idealerweise auf DNS-Ebene (z. B. Cloudflare).
- [ ] `info.php`, `phpinfo.php` und andere Testdateien vom Server entfernen.
- [ ] `WP_DEBUG_LOG` im Live-Betrieb abschalten oder die `debug.log` außerhalb des Web-Roots speichern.
- [ ] Zugriff auf `*.log`-Dateien und Dotfiles (`.env`, `.git`) auf Server-Ebene sperren.
- [ ] Verzeichnislisting deaktivieren (Apache: `Options -Indexes`, Nginx: `autoindex off`).
- [ ] Prüfen, dass `/wp-admin/install.php` keine neue Installation mehr anbietet.
- [ ] `xmlrpc.php` sperren, wenn du sie nicht brauchst (per `.htaccess` oder Cloudflare-Regel, ohne extra Plugin).
- [ ] Login absichern: starke Passwörter, Zwei-Faktor-Authentifizierung (2FA) und begrenzte Login-Versuche.
- [ ] Ein vollständiges Backup regelmäßig anlegen und außerhalb des Servers speichern.
- [ ] Vor jedem Deployment nach verirrten Dateien suchen (Logs, Backups, Testskripte).

Wer die Kommandozeile mag, kann die eigene WordPress-Website zusätzlich mit WPScan prüfen. WPScan ist in Kali Linux bereits enthalten.

## Fazit: WordPress Sicherheit ist vor allem Hygiene

Der Scan von fast 10 Millionen WordPress-Websites zeigt: Die größten Risiken entstehen selten durch WordPress selbst, sondern durch vergessene Dateien, offene Logs und veraltete Software. Schon eine Stunde Aufräumen nach der Checkliste oben erhöht die Sicherheit deiner WordPress-Seite deutlich.

## FAQ zur WordPress Sicherheit

### Ist WordPress unsicher?

Nein. Der WordPress-Core ist gut gepflegt. Die meisten Sicherheitslücken entstehen durch veraltete Plugins, alte PHP-Versionen und Fehler bei der Konfiguration.

### Sollte ich XML-RPC deaktivieren?

Wenn du weder die WordPress-App noch Pingbacks oder alte Schnittstellen nutzt: ja. Am ressourcenschonendsten sperrst du `xmlrpc.php` per `.htaccess` oder Firewall-Regel.

### Kann ich die REST API komplett abschalten?

Das ist nicht zu empfehlen, weil der Block-Editor sie braucht. Sinnvoller ist es, nur den Benutzer-Endpunkt für nicht angemeldete Besucher zu sperren.

### Wie prüfe ich, ob meine WordPress-Website betroffen ist?

Rufe `deine-domain.de/wp-content/debug.log`, `/info.php` und `/wp-json/wp/v2/users` im Browser auf. Erscheint dort Inhalt, solltest du handeln. Alternativ nutzt du WPScan oder einen Online-Sicherheitscheck.

## Quellen

- Reddit r/WordPress, „I scanned 37,518,110 root domains and found 9,939,667 WP websites“, 24.11.2026
- TLDWP: WordPress-Websites nach PHP-Version
