# Benutzung: Installation

## Installation in ein frisch installiertes Ubuntu-System aus dem LMN-Repo 

Das System muss sich innerhalb einer linuxmuster-net 7.x Umgebung befinden, dort als Client aufgenommen sein und Zugriff aufs Internet haben. Eventuell muss dafür die IP-Adresse auf der Firewall in die "NoProxy" Liste aufgenommen werden. 

- linuxmuster.net-Repo einbinden:
  ```
  # wget https://archive.linuxmuster.net/archive.linuxmuster.net.key -O - | apt-key add -
  # echo 'deb https://archive.linuxmuster.net/ bionic/' > /etc/apt/sources.list.d/lmn.list
  # apt update
  ```
- Paket installieren:
  ```
  # apt install linuxmuster-client-adsso
  ```
  - Frage nach "Voreingestellter Realm für Kerberos Version 5" einfach mit [ENTER] beantworten.
- Erstmaliges Setup mit Befehl:
  ```
  # linuxmuster-cloop-turnkey
  ```
  - Das Skript erfordert die Neueingabe eines Passwortes für den Profilbenutzer ``linuxadmin``.
  - Es fragt und empfiehlt, ein upgrade des Systems zu machen.
  - Für die Domänenanmeldung muss im weiteren Verlauf des Skripts das Passwort des _global-admin_ eingegeben werden.

Anschließend den Client neu starten und ein neues Image erstellen.
Die Installation kann per Linbo-Image auf andere Clients ausgerollt werden.

## Download eines vorbereiteten cloop-Images zum direkten Ausrollen an Clients

- [Basis Cloop mit Ubuntu 18.04.1](https://download.linuxmuster.net/client-cloops/v7/ubuntu1804basisClient.tbz), 2.9GB, MD5: 15b2c4ac88b45ac37b35ba445b27e029
- Inbetriebnahme:
  - Auspacken ins Linbo-Verzeichnis:  
  `# tar xjf ubuntu1804basisClient.tbz -C /srv/linbo`
  - Eintragen in die start.conf-Datei der entsprechenden Gruppe (Vorgabe: "linux")
  - Linbo-Bittorrent-Dienst neu starten:  
  `# systemctl restart linbo-bittorrent.service`
  - Nach dem Sync als `root` ausführen:  
  `# linuxmuster-distupgrade`  
  `# linuxmuster-client-adsso-setup`
  - Reboot.
  - Angelegter User heißt `linuxadmin`, Passwort `Muster!`.
  - Root via sudo von linuxadmin aus.
