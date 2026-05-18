# 🌐 Deutsche Lokalisierung (de) in Bahmni einrichten

Diese Anleitung beschreibt, wie die deutsche Sprache (`de`) in Bahmni (OpenMRS und Bahmni-Web-Container) aktiviert und eingerichtet wird.

---

## 1. `de` zur Liste der erlaubten Sprachen (`locale.allowed.list`) hinzufügen

Die erlaubten Sprachen werden in der OpenMRS-Datenbank gesteuert. Folge diesen Schritten, um Deutsch freizuschalten:

### Schritt 1: Mit der OpenMRS-Datenbank verbinden
Öffne ein Terminal und verbinde dich mit der MySQL-Datenbank im Docker-Container:

```bash
sudo docker exec -it bahmni-standard-openmrsdb-1 mysql -u'openmrs-user' -p'password' openmrs
```

### Schritt 2: Die Sprachliste erweitern
Führe das folgende SQL-Statement aus, um `de` zur Liste der erlaubten Sprachen hinzuzufügen:

```sql
UPDATE global_property 
SET property_value = 'en, es, fr, it, pt_BR, zh, hi, de' 
WHERE property = 'locale.allowed.list';
```

---

## 2. Die `locale_de.json` im Web-Container hinzufügen

Damit die Benutzeroberfläche auf Deutsch übersetzt werden kann, muss eine entsprechende Übersetzungsdatei im Web-Container vorhanden sein.

### Schritt 1: Shell im Web-Container öffnen
Wähle dich per Shell in den Bahmni-Web-Container ein:

```bash
sudo docker exec -it bahmni-standard-bahmni-web-1 sh
```

### Schritt 2: Deutsche Lokalisierungsdatei als Kopie der englischen Vorlage erstellen
Navigiere in das Lokalisierungsverzeichnis und kopiere die englische Sprachdatei als Grundlage für die deutsche Übersetzung:

```bash
cd /usr/local/apache2/htdocs/bahmni/micro-frontends-dist/i18n
cp locale_en.json locale_de.json
```