# Benutzung: Profil 

Das prinzipielle Vorgehen hat sich gegenüber dem bisherigen (LMN 6.2) Linux-Client nicht verändert. 

- Als Vorlage für alle Benutzerprofile wird das Profil eines lokalen Benutzers verwendet. Standardmäßig "linuxadmin"
- Das Home auf dem Server wird im lokalen Benutzerverzeichnis verlinkt
- Änderungen im lokalen Home gehen beim Abmelden/Synchronisieren des Clients verloren
- Einstellungen, die für alle Benutzer persistent auf dem Server gespeichert werden sollen, werden in das Serverhome in einen Einstellungsornder kopiert -- und wenn sie dort einmal vorhanden sind, nur noch von dort ins lokale Home velinkt.
- Einstellungen, die Benutzer wenn gewünscht auf dem Server speichern können sollen, werden, sofern dort vorhanden ins lokale Home verlinkt.
- Es können beliebig konfigurierte Links erstellt werden.