# ClanSphere 2010
-   [Voraussetzungen](#vorraussetzungen)
-   [Installation](#installation)
-   [Update von älteren Versionen](#update_old)
-   [Templates Platzhalter](#templates)
    -   [System](#templates_sys)
    -   [Module](#templates_mod)
-   [Abcodes](#abcodes)
-   [Unterstützte Server](#servers)

## Vorraussetzungen

- Webspace (möglichst mit FTP-Zugang)
- PHP 5.0 oder eine neuere Version auf dem Webserver
- Eine der folgenden Datenbanken (Dabei unterstütze PHP-Erweiterungen):
  - MySQL ab 4.0 (mysql, mysqli, pdo\_mysql)
  - PostgreSQL ab 8.1 (pgsql, pdo\_pgsql)
  - SQLite ab 3.0 (sqlite3, pdo\_sqlite)
  - Microsoft SQL Server ab 2005 (sqlsrv)

## Installation
Laden Sie den Inhalt (ausgenommen die 'debug.php', sowie die Verzeichnisse 'docs' und 'updates') auf Ihren Webspace und setzen Sie die entsprechenden Dateirechte in übergeordneten Verzeichnissen, um der install.php das Schreiben einer setup.php zu erlauben. Diese wird während der Installation angelegt, um die Datenbankverbindungsdaten zu sichern. Als nächstes öffnen Sie einen Browser Ihrer Wahl und rufen die install.php auf. Diese liefert nun alle folgenden Instruktionen, welche für die Installation notwendig sind.

## Update von älteren ClanSphere Versionen
Führen Sie den SQL Patch (wenn ein Neuer im 'updates' Verzeichnis vorhanden sein sollte, ansonsten überspringen Sie diesen Punkt) aus, indem dieser über das Browserfenster ausgeführt wird (Eingeloggt als Admin, zu finden unter dem Menüpunkt: System -&gt; Datenbank -&gt; Import). Laden Sie als nächstes den Inhalt (ausgenommen die 'debug.php', sowie die Verzeichnisse 'docs' und 'updates') auf Ihren Webspace und setzen Sie am 'uploads' Verzeichnis rekursiv die nötigen Dateirechte um Dateien hochladen zu können.

## Templates Platzhalter

### System Templates
| Platzhalter | Beschreibung |
| ----------- | ------------ |
| {func:charset} | Der Zeichensatz aus der setup.php wird ausgegeben, Standard ist UTF-8 |
| {func:errors} | Vom System erkannte Fehler werden ausgegeben (für Entwickler gedacht) |
| {func:memory} | Vom Script aktuell genutzter Arbeitsspeicher |
| {func:parse} | Anzeige der benötigten Ladezeit für die generierte Ausgabe |
| {func:queries} | Gibt die Anzahl der durchgeführten  SQL-Queries aus |
| {func:show} | Zeigt die über mod= und action= definierte Unterseite an |
| {func:sql} | Ausgabe der durchgeführten SQL-Queries (für Entwickler gedacht) |
| {func:title} | Der in den Optionen eingestellte Seiten-Titel wird angezeigt |

### Module Templates
| Platzhalter | Beschreibung |
| ----------- | ------------ |
| {articles:navlist} | Zeigt aktuelle Artikel an |
| {banners:navlist} | Auflistung aller eingetragenen Banner untereinander |
| {banners:navright} | Auflistung aller eingetragenen Banner nebeneinander |
| {banners:rotation} | Banner wechselt von Aufruf zu Aufruf |
| {board:navlist}  | Zeigt aktuelle Forum-Themen an |
| {buddys:navlist} | Zeigt Buddys an, die online sind |
| {clansphere:navglobals} | Gibt als Klapptexte die meisten superglobalen Variablen aus |
| {clansphere:navtime} | Zeigt die aktuelle Uhrzeit mit Datum und Zeitzone an |
| {count:navall} | Zeigt die Gesamtzahl an Besuchern |
| {count:navday} | Zeigt die Besucheranzahl des laufenden Tages |
| {count:navmon} | Zeigt die Besucheranzahl des laufenden Monats |
| {count:navone} | Zeigt die Anzahl an Besuchern, die aktuell online sind |
| {count:navusr} | Zeigt die Anzahl der registrierten Benutzer |
| {count:navyes} | Zeigt die Besucheranzahl des Vortags |
| {events:navcal} | Kalender des aktuellen Monats mit Terminen |
| {events:navnext} | Zeigt die kommenden Termine mit Namen und Datum |
| {files:navlist} | Zeigt die 4 zuletzt eingetragenen Downloads an |
| {files:navtop} | Zeigt die 4 Top Downloads an |
| {gallery:navlist} | Zeigt per Zufall ein Bild aus der Gallery |
| {members:navrand} | Zeigt einen zufälligen Member, mit Bild, Nickname, Namen, Funktion und  dabei seit |
| {news:navlist} | Die letzten News mit Datum und Kopfzeile (Anzahl einstellbar) |
| {shoutbox:navlist} | Anzeige einer Shoutbox |
| {users:navbirth} | Zeigt Benutzer, die am aktuellen Tag ihren Geburtstag haben |
| {users:navlang} | Auflistung der Sprachen, mit Flagge und Name, untereinander, sowie Wechselfunktion für Besucher und Benutzer |
| {users:navlang2} | Auflistung der Sprachen, mit Flagge, nebeneinander, sowie Wechselfunktion für Besucher und Benutzer |
| {users:navlast} | Benutzer, die sich zuletzt registriert haben |
| {users:navlogin} | Zeigt Extern ein Login-Formular und Intern eine Funktionsliste |
| {users:navonline} | Benutzer, die aktuell Online sind |
| {users:navonline\_ava} | Benutzer, die aktuell Online sind mit ihrem Avatar |
| {users:navonline\_pic} | Benutzer, die aktuell Online sind mit ihrem Bild |
| {users:navrand} | Zeigt zufällig einen Benutzer |
| {votes:navlist} | Zeigt die derzeit aktuelle Abstimmung an |
| {wars:navlist} | Die letzten Wars mit Spiel, Gegner und Ergebnis (Anzahl einstellbar) |
| {wars:navlist2} | Die letzten Wars mit Datum, Spiel, Gegner und Ergebnis (Anzahl einstellbar) |
| {wars:navnext} | Zeigt anstehende Wars mit Datum, Spiel und Gegner |
| {wars:navtop} | Gibt per Zufall eins als Topmatch markiertes Spiel mit Logos und Datum aus |


## Abcodes
| AbCode | Beschreibung |
| ------ | ------------ |
| \[html\]HTML\[/html\] | In diesem Bereich ist HTML erlaubt. Diese Funktion ist in den meisten Modulen gesperrt und ist nicht öffentlich zugänglich. |
| \[phpcode\]Code\[/phpcode\] | In diesem Bereich wird PHP-Code vom Webserver interpretiert. Diese Funktion kann man ausschließlich im Statische Seiten Modul verwenden und dort nur auf Admin Seiten ab Level 5. Der Code ist ohne "&lt; ? php" und "? &gt;" anzugeben. |
| \[php\]Code\[/php\] | Diese Funktion dient der Anzeige von PHP-Code mit farbigen Hervorhebung bestimmter Zeichen. "&lt; ? php" und "? &gt;" sind mit anzugeben. |
| \[u\]Text\[/u\]| Dieser Text wird unterstrichen dargestellt (underline).|
|\[b\]Text\[/b\] | Dieser Text wird fett dargestellt (bold). |
|\[i\]Text\[/i\] | Dieser Text wird kursiv dargestellt (italic).|
| \[s\]Text\[/s\] | Dieser Text wird durchgestrichen dargestellt (strike).|
| \[img\]Pfad\[/img\] | Diese Funktion zeigt ein Bild des angegebenen Pfades an (image).|
|\[img width=Breite height=Höhe\]Pfad\[/img\]|Diese Funktion zeigt ein Bild des angegeben Pfades mit angegebener Höhe und Breite an. |
| \[mail\]Adresse\[/mail\] | Diese Funktion erstellt einen Hyperlink auf eine E-Mail-Adresse. Bei Klick wird der Standard E-Mail-Browser geöffnet. Dies geschieht inzwischen allerdings auch automatisch, ist also nicht mehr notwendig. |
| \[url\]Adresse\[/url\] | Diese Funktion erstellt einen Hyperlink auf die angegebene Adresse. Valide Adressen werden aber inzwischen automatisch erkannt, ist in den meisten Fällen also unnötig. |
| \[url=Adresse\]Anzeige\[/url\] | Erstellt einen Hyperlink auf die angegebene Adresse mit der angegebenen Anzeige. |
| \[size=Größe\]Text\[/size\] | Dieser Text wird in der angegebenen Größe angezeigt. Maximale Größe ist 50.|
|\[left\]Text\[/left\]\ |Dieser Text wird links (left), rechts (right) oder mittig (center) angeordnet. Bei justify erscheint der Text als Blocksatz. |
|\[center\]Text\[/center\]\| |
|\[right\]Text\[/right\]\||
|\[justify\]Text\[/justify\]||
|\[list\]\\[\*\]Listen-Eintrag 1\\[\*\]Listen-Eintrag 2\\[/list\]|Erstellt eine Liste. Für jeden Eintrag muss ein \[\*\] geschrieben werden. |
| \[flag=Kürzel\] | Zeigt ein Icon mit der Flagge des angegebenen Landes an. Es ist das Kürzel des Landes anzugeben. Eine vollständige Liste ist bei Wikipedia zu finden: http://en.wikipedia.org/wiki/ISO\_3166-1\_alpha-2 |
| \[indent=Anzahl\]Text\[/indent\] | Rückt den Text um die angegebene Anzahl an Leerzeichen ein. |
| \[hr\] | Zeigt eine horizontale Trennlinie an. |
| \[quote\]Text\[/quote\] | Zeigt einen Text in einem hervorgehobenen Bereich an. Diese Funktion ist für Zitate gedacht. |
| \[quote=Zusatzinformationen\]Text\[/quote\] | Zeigt einen Text in einem hervorgehobenen Bereich an. Diese Funktion ist für Zitate gedacht. Die Zusatzinformationen erscheinen über dem Zitat. |
| \[clip\]Text\[/clip\] | Zeigt einen Text als Klapptext bzw. anfangs nicht an. Bei Klick auf Mehr, wird der Text auf- bzw zugeklappt.|
| \[clip=Anzeige\]Text\[/clip\] | Zeigt einen Text als Klapptext bzw. anfangs nicht an. Bei Klick auf die angegebene Anzeige, wird der Text auf- bzw zugeklappt. |

## Server Classes
Stand: 24.10.2007

Die folgenden Spiele und Programme werden derzeit im Server-Modul mit "Live-Stats" versorgt:

-   Americans Army
-   Armagetronad
-   Battlefield
-   Battlefield 2
-   Battlefield 2142
-   Battlefield Vietnam
-   Call of Duty
-   Call of Duty 2
-   Call of Duty 4
-   Call of Duty 5
-   C&C Renegade
-   Doom 3
-   Descent 3
-   Descent 3 Gamespy
-   Enemy Territory
-   Enemy Territory : Quake Wars
-   Fear
-   Halo
-   Hiddem & Dangerous 2
-   Half-Life & Mods
-   Half-Life Old
-   Half-Life 2
-   Jedi Knight: Jedi Academy
-   Jedi Knight 2
-   Medal Of Honor
-   No One Lives Forever
-   Painkiller
-   Quake 1 / Quakeworld
-   Quake 2
-   Quake 3 Arena
-   Quake 4
-   Return to Castle Wolfenstein
-   Rune
-   Soldier of Fortune
-   S.W.A.T.
-   TeamSpeak 2
-   Unreal Tournament 2003
-   Unreal Tournament 2004
-   Unreal Tournament Red Orchestra
-   Warsow
-   und viele weitere ..

*Letzte Aktualisierung: 31.05.2010*
