# Benutzung: Profil 

Das prinzipielle Vorgehen hat sich gegenüber dem bisherigen (LMN 6.2) Linux-Client nicht verändert. 

- Als Vorlage für alle Benutzerprofile wird das Profil eines lokalen Benutzers verwendet. Standardmäßig "linuxadmin"
- Das Home auf dem Server wird im lokalen Benutzerverzeichnis verlinkt
- Änderungen im lokalen Home gehen beim Abmelden/Synchronisieren des Clients verloren
- Einstellungen, die für alle Benutzer persistent auf dem Server gespeichert werden sollen, werden in das Serverhome in einen Einstellungsornder kopiert -- und wenn sie dort einmal vorhanden sind, nur noch von dort ins lokale Home velinkt.
- Einstellungen, die Benutzer wenn gewünscht auf dem Server speichern können sollen, werden, sofern dort vorhanden ins lokale Home verlinkt.
- Es können beliebig konfigurierte Links erstellt werden.

**Proxy-Auth und die Folgen**

Wenn im LMN7 Netzt die Authentifikation am Proxy als zwingend eingestellt ist und das SSO entsprechend konfiguriert ist, hat das zur Folge, dass der lokale Benutzer "linuxmadmin" (bzw. $template_user) nicht mehr ins Internet kann. Eine mögliche Lösung dieses Problems, ist es, die IP des Rechners, an dem geimagt werden soll in die "NoProxy" Liste der Firewall aufzunehmen. Bei Anmeldung des $template_users werden die Proxy Umgebungsvariablen gelöscht, so dass der $template_user auf dem Imaging Rechner ohne Proxy-Auth Internetzugriff hat.

## Grundprofil erstellen:

Als Vorlagenbenutzer anmelden, alles wie gewünscht einstellen.

## Anpassungen beim Login:

![](https://github.com/linuxmuster/linuxmuster-client-adsso/raw/master/doc/profil.png)

Details können der [[Hintergrund-Seite|Hintergrund::04 Profilanpassungen und Einstellungen im Serverhome]] entnommen werden.
