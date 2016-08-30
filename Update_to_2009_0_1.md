# UPDATE ClanSphere 2009.0 to ClanSphere 2009.0.1

## Deutsch
Der Update-Vorgang als solches ist in diesem Falle kein Besonderer, allerdings
sind einige Änderungen in ClanSphere zu beachten und gegebenenfalls anzupassen:

1. Die navlogin.php verwaltet nun alle möglichen Funktionalitäten des Platzhalters
   {users:navlogin}. Die alte Variante mit den Zahlen 2-4 dahinter angehängt, um
   andere Ansichten zu erlangen wird nun als Parameter übergeben, wobei 'icons',
   'horizontal' und 'picture' gültige Werte sind. Beispiel:
   {users:navlogin:style=icons}

2. Die veralteten XHTML-Funktionen aus BXCP 0.3 Zeiten fallen vorraussichtlich mit
   dem nächsten Major-Release heraus. Bis dahin sind diese nun über einen Eintrag
   in der Datei setup.php weiter verwendbar:
   $cs_main['xhtml_old'] = true;

3. Bitte nicht vergessen den SQL-Patch Nr. 19 auszuführen, da ClanSphere nun beim
   Cache unterscheidet ob UNICODE in PHP aktiv ist und das Resultat speichern
   muss, um den vom Cache gewohnten Performance-Boost zu erhalten. Durch diese
   Veränderung läuft ClanSphere nun in PHP 5.3 und neuer auch dann problemlos,
   wenn UNICODE als Erweiterung vorhanden ist und repariert sich selbst, wenn diese
   Erweiterung, z.B. durch ein Update auf PHP 6, nachträglich hinzukommen sollte.

Bei Fragen sehen Sie bitte im Wiki nach: [http://wiki.clansphere.net/Update](http://wiki.clansphere.net/Update)
Alternativ können Sie im Forum um Hilfe bitten: [http://board.clansphere.net](http://board.clansphere.net)

## English

The Update-Process itself is business as usual, but you should care about the
following changes and maybe customize that things on your page:

1. The navlogin.php file is now the center of all navlogin functionalities and
   decidedes on which theme files to use. The old way, passing 2-4 to the placeholder
   {users:navlogin} is no longer supported and replaced by a parameter with 'icons',
   'horizontal' and 'picture' as valid values. Example:
   {users:navlogin:style=icons}

2. The deprecated XHTML-Functions from BXCP 0.3 are going to be removed within the
   next Major-Release. If you want to use them on add this line to your setup.php file:
   $cs_main['xhtml_old'] = true;

3. Please do not forget to apply the SQL-Patch no_19 since ClanSphere is now able to
   detect wether UNICODE in PHP is available or not and saves the result in the Cache.
   This is required to keep the Performance-Boost provided by the Cache itself. Due to
   this change you can run ClanSphere with PHP 5.3 when the UNICODE extension is enabled
   and ClanSphere tries to repair itself when this is changed afterwards, e.g. with
   an Update to PHP 6 or something like that.

Please visit the wiki for questions: [http://wiki.clansphere.net/Update](http://wiki.clansphere.net/Update)
Alternatively ask for help in the board: [http://board.clansphere.net](http://board.clansphere.net)
