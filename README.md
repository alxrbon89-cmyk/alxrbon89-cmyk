## Linux-Administration · Einstieg

Ich lerne Linux-Administration, von Anfang an auf der Kommandozeile und per SSH auf eigenen Servern mit Ubuntu 24.04 und CentOS Stream 9.

- **LPIC-1 Linux Administrator** (Linux Professional Institute), bestanden im September 2026
- **LFCS** (Linux Foundation Certified System Administrator), in Vorbereitung

### Projekte

- **[lfcs-simulator-showcase](https://github.com/alxrbon89-cmyk/lfcs-simulator-showcase)**: Prüfungstraining für die LFCS an echten virtuellen Maschinen. Jede Aufgabe wird auf dem Server gelöst und danach automatisch am System geprüft. Hier stehen Beschreibung und Bilder, der Quellcode ist auf Anfrage einsehbar. Geübt werden alle fünf Themengebiete der LFCS:
  - **Betrieb und Bereitstellung:** Dienste und Prozesse, cron und Timer, Pakete, Kernel-Parameter, SELinux, Container, virtuelle Maschinen
  - **Netzwerk:** IP-Adressen und Namensauflösung, statische Routen, Firewall und NAT, SSH, Zeitserver, Bridge und Bonding, Reverse Proxy
  - **Speicher:** LVM, Dateisysteme, fstab, Swap, NFS, autofs
  - **Grundlegende Befehle:** Git, Dienste einrichten, Systemleistung, Grenzen für Dienste, Plattenplatz, SSL/TLS-Zertifikate
  - **Benutzer und Gruppen:** Konten, Umgebungsprofile, Ressourcengrenzen, ACLs, LDAP
  - **Störungssuche:** Der Simulator baut echte Fehler ein, etwa einen Webserver, der nicht startet. Sie werden über die Logs gefunden und behoben.
- **[ansible-lernen](https://github.com/alxrbon89-cmyk/ansible-lernen)**: Ansible-Übungsprojekt mit Rollen für SSH-Härtung, Benutzer und einen nginx-Webserver auf Ubuntu und CentOS.
- **[benutzer-anlegen](https://github.com/alxrbon89-cmyk/benutzer-anlegen)**: Bash-Skripte, die Linux-Benutzer aus einer Liste anlegen und wieder entfernen. Das Startpasswort wird als SHA-512-Hash gespeichert und muss bei der ersten Anmeldung geändert werden.

---

**English:** I am learning Linux administration on the command line, over SSH on my own Ubuntu and CentOS servers. LPIC-1 Linux Administrator (September 2026), currently preparing for the LFCS. Projects: an LFCS exam trainer on real virtual machines covering all five LFCS domains (operations, networking, storage, essential commands, users and groups) plus troubleshooting (showcase, source code on request), an Ansible practice project and Bash scripts for user management.
