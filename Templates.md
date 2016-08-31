# Templates

## Deutsch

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



## English
### System Templates

| Placeholder | Description |
| ----------- | ----------- |
| {func:charset} | Displays the charset used by the active language, default is ISO-8859-15 |
| {func:errors} | Displays errors that occur while running the script (use for development) |
| {func:memory} | Memory usage of the script |
| {func:parse} | Time needed to run the script is shown |
| {func:queries} | Number of used sql queries is shown |
| {func:show} | Loads the content file specified by mod= and action= within the URL |
| {func:sql} | List of used sql queries (use for development) |
| {func:title} | The title that is specified within the options dialog |


### Mod Templates

| Placeholder | Description |
| ----------- | ----------- |
| {articles:navlist} | Displays some articles |
| {banners:navlist} | All banners are listed line by line |
| {banners:navright} | All banners are listed without new line calls |
| {banners:rotation} | Banner image switches on every page change |
| {board:navlist} | Lists the most current board discussions |
| {buddys:navlist} | Shows online buddys |
| {clansphere:navglobals} | Holds many superglobal variables inside clipboxes |
| {clansphere:navtime} | Time, date and timezone is shown |
| {count:navall} | Total page visits as a number |
| {count:navday} | Page visits of the current day |
| {count:navmon} | Page visits of the current month |
| {count:navone} | Actual number of online visitors |
| {count:navyes} | Visitors of yesterday as a number |
| {events:navcal} | Calendar of the actual month with events in it |
| {events:navnext} | Upcoming events with name and date |
| {gallery:navlist} | Random picture from gallery is shown |
| {files:navlist} | Latest 4 Downloads |
| {gallery:navlist} | The 4 most downloaded files |
| {news:navlist} | Last published news with headline and date  |
| {shoutbox:navlist} | Displays a shoutbox |
| {users:navbirth} | Lists users that have their birthday on the current date |
| {users:navlang} | Lists all available languages with flag and name, also contains a quick change function for users and visitors |
| {users:navlang2} | Lists all available languages with flag in a single row, also contains a quick change function for users and visitors |
| {users:navlast} | Last few registrations of users |
| {users:navlogin} | login form when logged out, list of account functions when logged in (line by line) |
| {users:navonline} | Users who are actually watching the page |
| {votes:navlist} | Most current running vote is displayed |
| {wars:navlist} | Last few clanwars with game, enemy and scores |
| {wars:navnext} | Next few clanwars with date, game and enemy |
