# Ultimate Slicer Server

![Promo-Illustration](https://raw.githubusercontent.com/Taracraft/3D-Ultimate-Slicer-Server/main/assets/slicer-hero.png)

Der Ultimate Slicer Server verarbeitet Slicing-Aufträge aus Ultimate 3D Studio. Die HTTP-API nimmt Anfragen entgegen und verwaltet Aufträge; ein getrennter Worker führt die Verarbeitung aus. Engine-Dateien, Profile und Nutzdaten sind eigenständige Bestandteile. Ein vorhandener Quellcode oder ein erfolgreich gebautes Prüfimage reicht deshalb für einen nutzbaren Slicing-Dienst noch nicht aus.

**Aktueller Lieferstand:** Programmquellen und Paketwerkzeuge sind veröffentlicht. Verfügbare Quellreleases und Downloads stehen unter [Veröffentlichungen](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/releases). Die [Versionsmetadaten](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/main/packages/ultimate-slicer-server/release.json) beschreiben den Quellstand im Hauptzweig; dieser kann vom letzten Release abweichen. Der vollständige Runtime-Download mit Bambu Studio, PrusaSlicer und CuraEngine steht weiterhin aus. Die Supervisor-App bietet weiterhin kein freigegebenes Installationspaket an. Die [Entwicklungsübersicht](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Entwicklungsstand) erläutert diese Liefergrenzen.

## Dein Einstieg

| Rolle | Empfohlener Lesepfad | Ziel |
| --- | --- | --- |
| Anwender | [Home Assistant](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Home-Assistant) → [Profile und Engines](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Profile-und-Engines) → [Fehlerdiagnose](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Fehlerdiagnose) | Verbindung, Voraussetzungen und Fehler einordnen |
| Administrator | [Docker-Installation](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Docker-Installation) → [Architektur](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Architektur) → [Betrieb und Wiederherstellung](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Betrieb-und-Wiederherstellung) | Eine Installation vorbereiten und ihren Betrieb planen |
| Entwickler | [Quellumfang](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Quellumfang) → [Build und Tests](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Build-und-Tests) → [Entwicklungsstand](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Entwicklungsstand) | Quellen, Prüfungen und Auslieferung zusammenführen |

## Vor dem ersten Auftrag

Für den Betrieb müssen Anwendung, Engine-Paket, passende Profile und Laufzeitkonfiguration zusammenpassen. Prüfe deshalb zuerst den Veröffentlichungsstand und die konkret verfügbaren Pakete. Bereite anschließend Datenablagen, Zugangsdaten und das TLS-Vertrauen nach der Installationsanleitung vor. Erst eine eingerichtete Verbindung mit tatsächlich verfügbarer Engine ermöglicht die Prüfung eines Slicing-Auftrags.

Das erwartete Ergebnis dieser Vorbereitung ist eine nachvollziehbare Zusammenstellung aus Softwareversion, Engine-Bestand und Konfiguration. Ein erreichbarer HTTP-Endpunkt ist dabei nur ein Teilnachweis: Der Dienst kann antworten, während die für die Verarbeitung nötigen Dateien fehlen. In diesem Fall führt der nächste Schritt zur [Engine-Bestandsprüfung](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/wiki/Engine-Bestand), nicht zur Annahme einer fertigen Installation.

Das [Handbuch](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/main/Slicer-Server/HANDBUCH.md) ist der zentrale Einstieg für zusammenhängende Arbeitsabläufe. Die [API-Dokumentation](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/main/Slicer-Server/API.md) richtet sich an Integrationen. Prüfe vor einer Änderung einer bestehenden Installation die dokumentierten Voraussetzungen, Sicherungen und den vorgesehenen Rückweg.
