# Phase 15 – Docker-Integration

Dateien: `docker-compose.yml`, `Dockerfile` (Pool), `btcs-node/Dockerfile` (Node), `.env.example`, `.dockerignore`.

> **Stand:** In der Entwicklungsumgebung gibt es **keinen Docker-Daemon und kein Netzwerk.** Es wurde **kein Image gebaut und kein Container gestartet.** Geprüft wurde: `docker compose config` (Compose-Datei ist gültig und löst sich korrekt auf), das Python-Packaging (`pip install` der drei Pakete in ein leeres Zielverzeichnis, danach Import aller Module), der Node-Entrypoint im Trockenlauf und das Frontend-Bauen mit esbuild. Der erste echte Bau ist eine Live-Prüfung (`LIVE-CHECKS.md`).

## Aufbau
| Dienst | Image | Aufgabe | Ports (Host) |
|---|---|---|---|
| `node` | `btcs-node/Dockerfile` (Bitcoin Silver Core, aus dem Quellcode gebaut, fester Commit) | Bitcoin-Silver-Node, RPC nur intern | 10566 (P2P) |
| `pool` | `Dockerfile` (mehrstufig: Node baut das Frontend, Python 3.12 läuft) | Stratum, API, Dashboard, SQLite | 9882 (Stratum), 8787 (Dashboard) |

Netze: `internal` (`internal: true`, kein Weg nach außen) trägt den RPC zwischen Pool und Node. `edge` trägt P2P und die veröffentlichten Ports. **Der RPC-Port 10568 wird nirgends veröffentlicht.** Die RPC-Zugangsdaten erzeugt der Node beim ersten Start zufällig (`/secrets/node-rpc.env`, Modus 0600, Passwort nie in der Konfiguration oder im Log); beide Container laufen mit UID 1500, damit sie die Datei teilen.

Volumes (überleben Updates und Neustarts): `node-data` (Blockchain), `pool-data` (Datenbank, Block-Journal, Sicherungen), `secrets`.

## Anforderungen aus dem Auftrag
| Anforderung | Umsetzung |
|---|---|
| Automatischer Neustart | `restart: unless-stopped` |
| Healthchecks | Node: `bitcoin-cli getblockchaininfo` (Warmup zählt als gesund); Pool: Abruf von `/api/health/live` |
| Begrenzte Logdateien | `json-file`, 10 MB × 3 je Container |
| Geringer RAM | `mem_limit` (Node 2 GB, Pool 512 MB, per `.env`), `DBCACHE_MB` 300 |
| Saubere Trennung | zwei Container, ein internes Netz, Nur-Lese-Dateisystem und `cap_drop: ALL` für den Pool |
| Persistenz | drei benannte Volumes |
| ARM64 und AMD64 | beide Basis-Images sind Multi-Arch; Node-Image enthält pro Architektur das passende Bitcoin Core-Binary |
| Sicheres Beenden | Node 120 s, Pool 30 s Wartezeit |

## Start
```
cp .env.example .env            # Werte anpassen; fuer den Bau BTCS_REPO und BTCS_COMMIT eintragen
docker compose up -d --build
docker compose logs pool | tail                  # Dashboard hat kein Passwort
```
Dashboard: `http://<IP>:8787`. Die Node braucht für die erste Synchronisierung viele Stunden bis Tage (je nach Gerät); das Dashboard zeigt den Fortschritt. Der Pool gibt erst Jobs aus, wenn die Node synchron ist und eine Auszahladresse hinterlegt wurde.

## Mehrarchitektur-Bau
```
docker buildx build --platform linux/amd64,linux/arm64 -t <registry>/bitcoinsilver-solo-pool:<version> --push .
# Node: je Architektur NATIV bauen (Emulation waere viel zu langsam), dann die Manifeste zusammenfuehren (macht der Release-Workflow)
docker buildx build --platform linux/arm64 -t <registry>/bitcoinsilver-solo-pool-node:<version>-arm64 \
  --build-arg BTCS_REPO=... --build-arg BTCS_COMMIT=... --push btcs-node
```
Der automatisierte Bau läuft über GitHub Actions (`release.yml`: Node nativ auf amd64- und arm64-Runnern).

## Wichtig: Stratum-Port
Im Container lauscht der Pool immer auf **9882**. Den Port nach außen stellst du mit `STRATUM_PORT` in der `.env` ein. Die Einstellung „Stratum-Port" im Dashboard sollte in Docker auf 9882 bleiben (sonst stimmt die Port-Zuordnung nicht). Die Verbindungsseite zeigt über `PUBLIC_STRATUM_PORT` automatisch den Host-Port.

## Bekannte Grenzen
- Nicht gebaut, nicht gestartet (siehe oben). Mögliche Stolpersteine, die erst der echte Bau zeigt: Rechte auf den Volumes, Verhalten von `cap_drop: ALL` mit dem Release-Binary, `read_only` im Pool.
- `uvicorn` und `fastapi` werden beim Bau per `pip` geholt (Versionsgrenzen in `backend/pyproject.toml`, nicht festgenagelt). Für reproduzierbare Releases sollte in Phase 19 eine Sperrdatei ergänzt werden.
- Die Frontend-Abhängigkeiten werden mit `npm install` geholt (keine `package-lock.json`, weil hier kein Netzwerk war). Auch das gehört in Phase 19.
- Die Node läuft ohne Wallet (`disablewallet=1`). Die Auszahladresse gehört deiner eigenen Wallet.
