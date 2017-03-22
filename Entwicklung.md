# Vorraussetzungen
- Oracle JDK 8 / OpenJDK 8 + JavaFX
- git und git-flow

# Code auschecken
```bash
mkdir mediathekview
cd mediathekview
git clone https://github.com/mediathekview/MServer.git
git clone https://github.com/mediathekview/MSearch.git
cd MServer
```

# Workflow
Siehe MediathekView Wiki: [Entwicklung: git-flow](https://github.com/mediathekview/MediathekView/wiki/Entwicklung:-git-flow)


# Bauen und starten an der Kommandozeile
```bash
cd MediathekView
./gradlew run
```
# Entwicklung mit Netbeans
* Verzeichnisse `MServer` und `MSearch` mit Netbeans öffnen

# Entwicklung mit Eclipse
* Falls noch nicht vorhanden: [Plugin buildship](https://projects.eclipse.org/projects/tools.buildship) installieren
* Projekt `MServer` als Gradle-Projekt importieren. `MSearch` wird automatisch mit importiert.

# Erstellung und Ausführung von Tests
* es wird nicht die Standardstruktur für Tests (`src\test`) verwendet: Hintergründe siehe [Issue 108](https://github.com/mediathekview/MServer/issues/108)
* stattdessen gibt es folgende eigenständige Testverzeichnisse inklusive der gleichnamigen Gradle-Tasks:
    * `developTest`: UnitTests ohne Zugriffe auf Mediatheken (Verwendung von Mocks)
    * `integrationTest`: IntegrationTests inklusive Zugriffe auf die Mediatheken
    * `performanceTest`: PerformanceTests
* im Travis-CI-Build werden `developTest `und `integrationTest `ausgeführt. 
