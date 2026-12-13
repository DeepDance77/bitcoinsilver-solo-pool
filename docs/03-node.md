# Node-Container (Bitcoin Silver Core)

Stand: Das Image baut die Node **aus dem Quellcode** (fester Commit, MIT-Lizenz), weil es keine ARM64-Binaries gibt. Im GitHub-Lauf gebaut und gestartet: amd64 und arm64 (Version v31.1.3, siehe `docs/01-messung.md`); im Regtest nahm die amd64-Node drei Blöcke des Pools an. Auf dem **Raspberry Pi 5** ist nichts getestet.

| Datei | Zweck |
|---|---|
| `btcs-node/Dockerfile` | Mehrstufig: holt den festen Commit, baut mit CMake (ohne Wallet, GUI, Tests, IPC), schlanke Laufzeitstufe, Healthcheck |
| `btcs-node/versions.env` | Quell-Repository, Tag und **Commit** (der Bau bricht ab, wenn der Commit nicht passt) |
| `btcs-node/entrypoint.sh` | Erzeugt RPC-Zugangsdaten, schreibt `bitcoinsilver.conf` (nur `rpcauth`-Hash), startet `bitcoinsilverd` |
| `btcs-node/healthcheck.sh` | Gesund, wenn RPC antwortet; Warmup gilt als gesund |

## Bau
GitHub Actions bauen jede Architektur **nativ** (amd64 auf `ubuntu-latest`, arm64 auf `ubuntu-24.04-arm`), weil der Bau unter Emulation viele Stunden dauern würde. Der Bau selbst auf dem Pi (`docker compose build`) ist möglich, dauert aber sehr lange; besser sind die fertigen Images aus der GitHub Container Registry.

## Sicherheit
- Zufälliges RPC-Passwort, nur in `/secrets/node-rpc.env` (0600); `bitcoinsilver.conf` enthält nur den gesalzenen Hash.
- Wallet nicht eingebaut und abgeschaltet: keine privaten Schlüssel auf der Node.
- RPC-Port 10567 wird nie veröffentlicht. Veröffentlicht wird nur P2P 10566.
- Der Quellcode des Forks wurde **nicht auf Schadcode geprüft**. Die Wahl dieses Projekts ist deine Entscheidung; es ist ein kleines Projekt mit wenigen Entwicklern.

## Einstellungen
`BTCS_NETWORK` (main/test/regtest), `DBCACHE_MB`, `MAX_CONNECTIONS`, `PRUNE_MB` (0 = aus, sonst mindestens 550), `RPC_ALLOW_IP`.

## Peers
Der Entrypoint hilft bei 0 Verbindungen nach, indem er Adressen aus `getnodeaddresses` und (nur Mainnet) die im Quellcode genannten Seed-Adressen per `addnode … onetry` versucht. Das ist gegen eine gefälschte CLI getestet, **nicht** gegen eine echte Node mit Peers.
