# n8n selbst hosten – Docker Compose mit PostgreSQL und automatischem HTTPS

Eine schlanke, produktionstaugliche Grundkonfiguration, um [n8n](https://n8n.io) auf dem eigenen Server zu betreiben – ohne monatliche Cloud-Gebühren und mit Ihren Daten in Ihrer Hand (z. B. Hetzner, Netcup, IONOS, Strato).

- **n8n** (aktuelle Version, Task Runner aktiv, Telemetrie aus)
- **PostgreSQL 17** statt SQLite – stabil auch bei vielen Ausführungen
- **Caddy** als Reverse Proxy mit **automatischem Let's-Encrypt-Zertifikat**
- n8n ist nur über Caddy erreichbar, nie direkt aus dem Internet
- alte Ausführungen werden nach 14 Tagen automatisch gelöscht

## Schnellstart

Voraussetzungen: Linux-Server mit Docker, eine (Sub-)Domain, deren A-Record auf den Server zeigt, Ports 80 und 443 offen.

```bash
git clone https://github.com/Christof999/n8n-selbst-hosten.git
cd n8n-selbst-hosten
cp .env.example .env
# .env anpassen: DOMAIN, POSTGRES_PASSWORD und N8N_ENCRYPTION_KEY setzen, z. B.:
#   openssl rand -hex 24
docker compose up -d
docker compose logs -f n8n
```

Danach `https://IHRE-DOMAIN` öffnen und das Besitzerkonto anlegen.

> **Wichtig:** Bewahren Sie `N8N_ENCRYPTION_KEY` sicher und offline auf. Ohne ihn lassen sich gespeicherte Zugangsdaten in n8n nach einem Umzug oder Restore nicht mehr entschlüsseln.

## Was hier fehlt – und wo es das gibt

Diese Konfiguration ist bewusst minimal. Für den Dauerbetrieb braucht man zusätzlich Absicherung des Servers, Backups, Updates und einen Plan für den Ernstfall. Das alles steckt im **[n8n-selbst-hosten-Starter-Kit (19 €)](https://vorlagen.soergel-design.de/n8n-selbst-hosten/)**:

| | Dieses Repo | Starter-Kit |
|---|:---:|:---:|
| docker-compose.yml, Caddyfile, .env-Vorlage | ✓ | ✓ |
| `install.sh`: frischer Ubuntu/Debian-Server in einem Befehl (Updates, Firewall, Docker, Secrets, Start) | | ✓ |
| Kostenlose HTTPS-Adresse ohne eigene Domain (sslip.io) | | ✓ |
| `backup.sh` täglich per Cron (14 Tage), `restore.sh`, `update.sh` mit Backup vorher | | ✓ |
| Anleitung als PDF (14 Seiten, Deutsch): Server wählen, Domain, Absicherung, Fehlerbehebung, Checkliste | | ✓ |
| 3 Start-Workflows zum Importieren | | ✓ |

Getestet mit n8n 3.4.5, PostgreSQL 17 und Ubuntu 24.04 (Dezember 2026).

**Lieber einrichten lassen?** Ich richte n8n auf Ihrem Server (oder einem neuen auf Ihren Namen) zum Festpreis ein, inklusive Backups und Übergabe: [info@soergel-design.de](mailto:info@soergel-design.de)

## Lizenz und Hinweis

Die Dateien in diesem Repository stehen unter der MIT-Lizenz. Unabhängiges Projekt, nicht mit der n8n GmbH verbunden; „n8n“ ist eine Marke der n8n GmbH. n8n selbst steht unter der [Sustainable Use License](https://docs.n8n.io/sustainable-use-license/) – für den internen Einsatz im eigenen Unternehmen ist Selbsthosten erlaubt.
