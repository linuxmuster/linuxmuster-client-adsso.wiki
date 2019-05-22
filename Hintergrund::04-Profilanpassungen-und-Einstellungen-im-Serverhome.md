# Hintergrund: Profil

Um das vom Vorlagenbenutzer kopierte Profil weiter anzupassen, werden wie in [[Boot und Anmeldevorgang|Hintergrund::03 Boot und Anmeldevorgang]] beschrieben, die Skripte im Verzeichnis `/etc/linuxmuster-client/login.d` in lexikalischer Reihenfolge gesourced und abgearbeitet. 

- Alle zu berücksichtigenden Skripte müssen die Dateiendung `.sh` haben
- Die Ausführung der Skripte kann in jedem Skript mit `return` unterbrochen werden, wenn eine Bedingung gegeben ist, unter der die folgenden Skripte nicht mehr ausgeführt werden sollen. So wird beispielsweise in `00_userinfo.sh` die weitere Ausführug aller Skripte abgebrochen, wenn sich der `$template_user` anmeldet.

## Mitgelieferte Skripte

### `00_userinfo.sh`

Bei bestehender Verbindung zum AD wird eine Datei `/tmp/$USER` erzeugt, in der alle im AD vorhandenen Informationen eines Benutzers enthalten sind.

### `01_environment.sh`

List die in `00_userinfo.sh` erzeugte Datei `/tmp/$USER` ein (wenn sie exisiert) und initialisiert Umgebungsvariablen, auf die die folgenden Skripte zugreifen können:

- UNIXHOME  
- SCHOOL
- STUDENTGROUPS
- PROJECTGROUPS
- SHAREFOLDER="$HOME/$share_folder"
- PGROUP
- SROLE
- SCHOOLDIR="/srv/samba/schools/$SCHOOL"
- STUDENTHOMES="$SCHOOLDIR/students"
- SHAREDIR="$SCHOOLDIR/share"
- CLASSSHARES="$SHAREDIR/classes"
- TEACHERSHARE="$SHAREDIR/teachers"
- PROJECTSHARES="$SHAREDIR/projects"
- SCHOOLSHARE="$SHAREDIR/school"

### `02_sharelinks.sh`

Erstellt die Links auf die Shares nach den Vorgaben in der Konfigurationsdatei `/etc/linuxmuster-client-adsso.conf`

### `03_settings_folder.sh`

Erstellt den Ordner für die servergespeicherten Einstellungen auf dem Serverhome des Benutzers nach der Vorgabe in der Konfigurationsdatei `/etc/linuxmuster-client-adsso.conf` (Variable `$server_settings`) .

