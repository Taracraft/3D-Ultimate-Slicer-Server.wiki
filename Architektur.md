# Architektur

Die HTTP-API nimmt Anfragen entgegen und verwaltet Aufträge. Der Worker verarbeitet sie in einem getrennten, netzwerklosen Container. Engine- und Profilverzeichnisse werden schreibgeschützt eingebunden. Konfiguration, Eingaben und Ergebnisse bleiben außerhalb des Images.

Die Compose-Datei trennt Initialisierung, API und Worker. Der Docker-Socket gehört nicht in diese Laufzeitcontainer. Details stehen in [Laufzeitkonfiguration](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/RUNTIME_INSTALLATION.md) und [Berechtigungen](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/RUNTIME_PERMISSIONS.md).
