# Installation mit Docker

Für die Entwicklung werden Linux/amd64, Python sowie Docker mit Compose benötigt. Der vollständige Enginebestand muss separat bereitgestellt werden; das Prüfimage allein kann nicht slicen.

1. Das Repository klonen und den [Build-Kontext](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/DOCKER_QUICKSTART.md) erstellen.
2. Das Image aus der festgelegten Basis bauen.
3. Daten, Profile, Engine-Dateien, API-Secret und TLS-Zertifikat vorbereiten.
4. Die [Laufzeitkonfiguration](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/RUNTIME_INSTALLATION.md) prüfen, bevor Dienste gestartet werden.

Beim Wechsel einer vorhandenen Installation zuerst die [Migrationshinweise](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/MIGRATION.md) beachten. Eine fehlende Engine wird nicht durch einen automatischen Download ersetzt.
