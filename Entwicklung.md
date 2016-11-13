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

