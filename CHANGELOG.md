# Änderungen

## 0.1.4
- Die Einstellungen zeigen ganz oben die **laufende Version** (auch in `/api/settings` und `/api/health` als `version`), damit man nach einem Update sieht, ob die neue Version wirklich läuft.
- **Fehler behoben: Die Einstellungen „Datenbank-Cache“, „Maximale Verbindungen“ und „Speicher begrenzen“ wurden nur gespeichert und nie an die Node weitergegeben.** Jetzt schreibt der Pool sie in `node-tuning.env`, die die Node beim Start liest (nur Werte, die vom Standard abweichen). Sie wirken nach einem Neustart der App; liest die Node die Datei vor dem Pool, braucht es einen zweiten Neustart. Nicht mit einer echten Node getestet.
- „Speicher begrenzen“ heißt jetzt **„Prune-Modus (Speicher begrenzen)“**, mit klarerem Hilfetext.

## 0.1.3
- **Fehlerbehebung (Anzeige):** Auf dem Reiter „Blöcke" und in den englischen Texten stand „501 Bestätigungen" (Rest aus einer anderen Coin-Vorlage). Richtig sind **201** (Reife 200 Blöcke), wie es der Pool intern rechnet. Nur die Anzeige war falsch.

## 0.1.2
- **Fehlerbehebung:** Die Node stürzte auf dem Pi direkt nach dem Start ab („Unable to bind to 127.0.0.1:10567 … Failed to listen on any port“), weil der interne RPC-Port 10567 gleich dem Onion-Anschluss der Node (P2P-Port 10566 + 1) war. Der interne RPC-Port ist jetzt **10568** (wird weiterhin nie veröffentlicht). Der Fehler fiel im Test vorher nicht auf, weil dort andere Portnummern liefen; neu: ein Test auf die Port-Regel und ein Rauchtest mit dem echten Entrypoint im Workflow „Node-Image“.

## 0.1.1
- Dashboard-Port ist jetzt **8787** statt 8786, weil 8786 bei ControlMyMiner belegt ist. Stratum (9882) und P2P (10566) bleiben. Sonst keine Änderung.

## 0.1.0

Erste Version des Bitcoin Silver Solo Pools (BTCS). Der Pool-Kern stammt aus dem Bitcoin Solo Pool, die Oberfläche aus den anderen DeepDance-Solo-Pools.
- Node: **Bitcoin Silver Core** (`bitcoin-silver/core`, Tag version31.1.3, MIT), **aus dem Quellcode gebaut** (es gibt keine ARM64-Binaries), fester Commit, amd64 und arm64 nativ in GitHub Actions. P2P 10566, RPC 10568 (nie veröffentlicht).
- Chain-Parameter aus dem gelesenen Quellcode: Adressen `B…` (Versionsbyte 26), `3…` (P2SH), `bs1q…` (SegWit); Taproot (`bs1p…`) wird vom Pool abgelehnt. Coinbase-Reife **200** Blöcke (nicht 100 wie bei Bitcoin). Ein Coinbase-Output plus Witness-Commitment.
- Stratum V1, SHA256d. Pool-Ports: Dashboard 8787, Stratum 9882.
- Dashboard: Kopf „DeepDance Bitcoin Silver Solo Node“, SHA-256-Hinweis, Projekt-Reiter, Spendenzeile, zweisprachig (DE/EN), Icon wie im App Store.
- Geprüft im GitHub-Lauf: Python-Tests (604), Frontend-Tests; **Node aus dem Quellcode gebaut (amd64 und arm64, v31.1.3)**; **Regtest mit der echten Node: 3 Pool-Blöcke angenommen**, Fehlerfälle abgelehnt; **Adress-Prüfung des Pools stimmt mit `validateaddress` der Node überein** (`B…`, `3…`, `bs1q…`; Taproot lehnt der Pool bewusst ab).
- **Nicht geprüft:** Mainnet-Blockbau, Synchronisierung, Raspberry Pi 5, 5tratumOS/Umbrel, echter Blockfund; siehe `docs/LIVE-CHECKS.md`. Nicht produktionsreif.
