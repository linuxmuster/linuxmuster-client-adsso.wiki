# Hintergrund: Profil

Um das vom Vorlagenbenutzer kopierte Profil weiter anzupassen, werden wie in [[Boot und Anmeldevorgang|Hintergrund::03 Boot und Anmeldevorgang]] beschrieben, die Skripte im Verzeichnis `/etc/linuxmuster-client/login.d` in lexikalischer Reihenfolge gesourced und abgearbeitet. 

- Alle zu berücksichtigenden Skripte müssen die Dateiendung `.sh` haben
- Die Ausführung der Skripte kann in jedem Skript mit `return` unterbrochen werden, wenn eine Bedingung gegeben ist, unter der die folgenden Skripte nicht mehr ausgeführt werden sollen. So wird beispielsweise in `00_userinfo.sh` die weitere Ausführug aller Skripte abgebrochen, wenn sich der `$template_user` anmeldet.

## Mitgelieferte Skripte

### `00_userinfo.sh`

