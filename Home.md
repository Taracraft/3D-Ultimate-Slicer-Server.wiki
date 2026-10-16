# Ultimate Slicer Server – Wiki

Diese Wiki-Ausgabe ist aus den versionierten Dokumentationsquellen des
Slicer-Repositories abgeleitet. Maßgeblich bleiben die ausdrücklich beschriebenen
Release- und Betriebsgrenzen; die Dokumentation ersetzt keine Systemabnahme.

## Einstieg

- [Quellumfang und Repository](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Quellumfang)
- [Build und Tests](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Build-und-Tests)
- [Engine-Bestand und 10-GB-Frage](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Engine-Bestand)
- [Architektur](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Architektur)
- [Docker-Installation](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Docker-Installation)
- [Home Assistant verbinden](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Home-Assistant)
- [Profile und Engines](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Profile-und-Engines)
- [Betrieb und Wiederherstellung](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Betrieb-und-Wiederherstellung)
- [Fehlerdiagnose](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Fehlerdiagnose)
- [Lizenz und Nutzung](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Lizenz-und-Nutzung)
- [Release-Abnahme](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Release-Abnahme)

Aktuell vorhanden sind API/Worker, native Paketbauer und Installerverträge,
Docker-Kontext und Compose-Kandidat, Engine-Staging-/Aktivierungsverträge,
Offline-Profilnachweise und isolierte Tests. Die unabhängige echte Linux-,
Engine-, TLS-, Upgrade-/Restore- und HA/HACS-Betriebsabnahme bleibt getrennt.

Der aktuelle [Docker-Schnellstart](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/14ae378a837685b8cbd9a41bcf03afe3c53b8144/Slicer-Server/DOCKER_QUICKSTART.md) erläutert
Arbeitsverzeichnisse, alle Compose-Eingaben und die Grenze zwischen Build,
Leerlaufprüfung und echtem Slicing. Die Betriebsinstallation mit vollständig
freigegebener Engine ist noch kein abgenommener Ein-Klick-Ablauf.


## Release-Reihenfolge

[Gemeinsamer Release-Status](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/14ae378a837685b8cbd9a41bcf03afe3c53b8144/Slicer-Server/RELEASE_STATUS.md): erst den vollständigen
Release einschließlich Engines, Hostintegration, Paketen und Veröffentlichung
abschließen (R); danach den veröffentlichten Stand auf sauberem Linux prüfen
(V). Produktiver Pilot und Migration bleiben eigene Aufträge (L). Diese
Reihenfolge ist keine vorgezogene technische oder produktive Freigabe.


---
Dokumentationsquelle: [`14ae378a`](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/tree/14ae378a837685b8cbd9a41bcf03afe3c53b8144/Slicer-Server/wiki).
