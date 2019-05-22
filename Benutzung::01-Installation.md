# Benutzung: Installation

## Installation in ein frisch installiertes Ubuntu-System aus dem LMN-Repo 

Das System muss sich innerhalb einer linuxmuster-net 7.x Umgebung befinden, dort als Client aufgenommen sein und Zugriff aufs Internet haben. Eventuell muss dafür die IP-Adresse auf der Firewall in die "No-Proxy" Liset aufgenommen werden. 

- linuxmuster.net-Repo einbinden:
  - `# wget https://archive.linuxmuster.net/archive.linuxmuster.net.key -O - | apt-key add -`
  - `# echo 'deb https://archive.linuxmuster.net/ bionic/' > /etc/apt/sources.list.d/lmn.list`
  - `# apt update`
- Paket installieren:
  - `# apt install linuxmuster-client-adsso`
  - Frage nach "Voreingestellter Realm für Kerberos Version 5" einfach mit [ENTER] beantworten.
- Setup mit Befehl:
  - `# linuxmuster-client-adsso-setup`
  - Für die Domänenanmeldung muss im Verlauf des Skripts das Passwort des _global-admin_ eingegeben werden.
  - Anschließend den Client neu starten.
- Installation kann per Linbo-Image auf andere Clients ausgerollt werden.


## Download eines vorbereiteten cloop-Images zum direkten ausrollen an Clients

- [Linbo-Testimage mit Ubuntu 18.04.1 Version 20181121 (4.4GB Betriebssystem)](http://fleischsalat.linuxmuster.org/ova/ubuntu18041_20181121.cloop.tar.gz), 1.8GB, MD5: c32dcc92d25f6edfe2445af04f500450
- Inbetriebnahme:
  - Auspacken ins Linbo-Verzeichnis:  
  `# tar xf ubuntu18041_20181121.cloop.tar.gz -C /srv/linbo`
  - Eintragen in die start.conf-Datei der entsprechenden Gruppe.
  - Linbo-Bittorrent-Dienst neu starten:  
  `# systemctl restart linbo-bittorrent.service`
  - Nach dem Sync als `root` ausführen:  
  `# linuxmuster-distupgrade`  
  `# linuxmuster-client-adsso-setup`
  - Reboot.
  - Angelegter User heißt `linuxmuster`, Passwort `Muster!`.
  - Root-Passwort `Muster!`
