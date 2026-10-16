# Build und Tests

Die Quellen werden mit Python-Tests und einer eigenen GitHub-Actions-Pipeline geprüft. Der Build-Kontext übernimmt eine feste Auswahl der benötigten Dateien.

```sh
python3 Slicer-Server/build_repository.py --verify .
python3 Slicer-Server/verify_profile_sources.py --source-root .
python3 -m pytest -q tests
```

Die Python-Abhängigkeiten stehen in `requirements-test.txt`. Für den Imagebau siehe [Docker-Schnellstart](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/DOCKER_QUICKSTART.md); für isolierte Laufzeitprüfungen [Container-Tests](https://github.com/Taracraft/3D-Ultimate-Slicer-Server/blob/48fc0f68801389b49cc82561cf7963f913e3df8e/Slicer-Server/CONTAINER_TESTING.md).
