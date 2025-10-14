## Standard-Bahmni-Konfiguration und -Daten für Bahmni Standard
======================================================================

Eine detaillierte Erklärung zu jeder Konfiguration findest du im **Bahmni-Wiki**:  
👉 [Implementer’s Guide](https://bahmni.atlassian.net/wiki/spaces/BAH/pages/2392073/Implementer+s+Guide)

---

## Docker-Image-Build

Das Docker-Image `bahmni/standard-config` wird mithilfe von **GitHub Actions** erstellt.  

Um das Image **lokal** zu erstellen, führe den folgenden Befehl aus:

```shell
docker build -t bahmni/standard-config -f package/docker/Dockerfile .
```

### So dockerisierst du dein eigenes Konfigurations-Repository:

1. Kopiere das Verzeichnis `package/docker` in dein Repository.  
2. Füge in der `Dockerfile` je nach Bedarf **COPY**-Anweisungen hinzu oder entferne sie.  
3. Führe nach der Aktualisierung des Repository- und Image-Namens den folgenden Befehl aus:  
    > docker build -t {repository}/{image-name} -f package/docker/Dockerfile .
4. Optional kannst du **GitHub Actions** aus dem Verzeichnis `.github/workflows` hinzufügen.

---

## Verwendung der Konfigurationsdateien zur Änderung des Website-Layouts

Um das Erscheinungsbild der Bahmni-Website zu ändern, musst du die entsprechenden **JSON-Dateien** im Verzeichnis  
`standard-config > openmrs > apps` bearbeiten.  

Fast alle Unterordner im Ordner `apps` enthalten eine `apps.json` und eine `extension.json` –  
mit Ausnahme der Ordner **customDisplayControl** und **dbNameCondition**.  

Die Ordner **clinical**, **home**, **ipdDashboard**, **registration** und **reports** enthalten zusätzliche JSON-Dateien mit standortspezifischen Konfigurationen.

Im Allgemeinen entsprechen die Namen dieser Ordner dem Teil der URL, der nach `bahmni` folgt –  
z. B. `localhost/bahmni/{folder_name}`.  
Wenn du also Änderungen an der Website vornehmen möchtest, überprüfe die aktuelle URL und finde den entsprechenden Ordner.

Sobald die Änderungen gespeichert sind, kannst du einfach die Seite neu laden –  
**ein Neustart des Docker-Containers ist nicht erforderlich**.

---

### Beispiel 1: Ändern der Startseite auf localhost

Um die Startseite zu ändern, bearbeite die Datei  
`whiteLabel.json`, die sich unter  
`standard-config > openmrs > apps > home` befindet.

Wenn du z. B. den Begrüßungstext ändern möchtest, bearbeite folgenden Eintrag:

```json
"homePage": {
    "header_text": "<b>WELCOME TO<br />BAHMNI EMR & HOSPITAL SERVICE",
    "logo": "/bahmni_config/openmrs/apps/home/logo.png",
    "title_text": " "
},
```

Wenn du die Option **„ANALYTICS“** (eine der sechs Optionen unten) entfernen möchtest,  
ändere die Variable `"enabled"` auf `false`:

```json
{
    "enabled": true,
    "name": "metabase",
    "title": "Analytics",
    "logo": "/bahmni/images/analytics.png",
    "link": "/metabase"
}
```

---

### Beispiel 2: Bearbeiten des Dashboards im „home“-Ordner

Wenn du auf der Startseite **„CLINICAL SERVICE“** auswählst und dich anmeldest,  
wirst du zu einer Seite mit 13 Schaltflächen wie **„Registration“**, **„Programs“** usw. weitergeleitet.  

Wenn du einige dieser Buttons ausblenden möchtest, bearbeite die Datei  
`extensions.json` im Verzeichnis  
`standard-config > openmrs > apps > home`.  

Diese JSON-Objekte besitzen **keine `"enabled"`-Variable**,  
daher musst du den entsprechenden Eintrag **löschen**, um ihn von der Seite zu entfernen –  
z. B. den folgenden Eintrag, um **„AtomFeedConsole“** auszublenden:

```json
"atomfeedConsole": {
  "id": "bahmni.atomfeed.console",
  "extensionPointId": "org.bahmni.home.dashboard",
  "type": "link",
  "translationKey": "MODULE_LABEL_ATOMFEED_CONSOLE_KEY",
  "url": "/atomfeed-console",
  "icon": "fa fa-terminal",
  "order": 13,
  "requiredPrivilege": "app:admin"
},
```
