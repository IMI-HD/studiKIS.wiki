# Installation und Konfiguration von Bahmni Standard auf einer VM

Bahmni läuft in diesem Setup auf einer **Ubuntu VM** mit folgenden Ressourcen:  

- **4 CPU-Kerne**  
- **16 GB RAM**  
- **256 GB Speicher**  

---

## Voraussetzungen

Vor der Installation müssen folgende Pakete installiert sein:

- [Docker](https://docs.docker.com/get-docker/)  
- [Docker Compose](https://docs.docker.com/compose/install/)  
- [Git](https://git-scm.com/downloads)  

---

## Installation

1. **Repository klonen**
   
   ```bash
   git clone https://github.com/Bahmni/bahmni-docker.git
   cd bahmni-docker/bahmni-standard
2. **Konfiguration anpassen**

   In der Datei .env den Profilwert auf bahmni-standard ändern:
   ```bash
   COMPOSE_PROFILES=bahmni-standard,metabase

3. **Images herunterladen**
   ```bash
   docker compose pull

4. **Apache2 stoppen**
   Da Apache2 Port 80 nutzt, muss der Dienst gestoppt werden:
   ```bash
   sudo service apache2 stop
5. **Bahmni starten**
   ```bash
   docker compose up -d
6. **Odoo 16 konfigurieren**
    Da Odoo 16 einen permission denied Error wirft muss folgender Befehl beim ersten Start ausgeführt werden. 
    ```bash
    docker compose exec -it --user root odoo chown -R odoo:odoo /var/lib/odoo/filestore && docker compose restart odoo