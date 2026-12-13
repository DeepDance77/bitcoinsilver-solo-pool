# Änderungen

## 0.1.0

Erste Version des Bitcoin Silver Solo Pools (BTCS). Der Pool-Kern stammt aus dem Bitcoin Solo Pool, die Oberfläche aus den anderen DeepDance-Solo-Pools.
- Node: **Bitcoin Silver Core** (`bitcoin-silver/core`, Tag version31.1.3, MIT), **aus dem Quellcode gebaut** (es gibt keine ARM64-Binaries), fester Commit, amd64 und arm64 nativ in GitHub Actions. P2P 10566, RPC 10567 (nie veröffentlicht).
- Chain-Parameter aus dem gelesenen Quellcode: Adressen `B…` (Versionsbyte 26), `3…` (P2SH), `bs1q…` (SegWit); Taproot (`bs1p…`) wird vom Pool abgelehnt. Coinbase-Reife **200** Blöcke (nicht 100 wie bei Bitcoin). Ein Coinbase-Output plus Witness-Commitment.
- Stratum V1, SHA256d. Pool-Ports: Dashboard 8786, Stratum 9882.
- Dashboard: Kopf „DeepDance Bitcoin Silver Solo Node“, SHA-256-Hinweis, Projekt-Reiter, Spendenzeile, zweisprachig (DE/EN), Icon wie im App Store.
- Geprüft: Python-Tests (604). Alles, was eine echte Node braucht, ist **noch nicht** bestätigt; siehe `docs/LIVE-CHECKS.md`. Nicht produktionsreif.
