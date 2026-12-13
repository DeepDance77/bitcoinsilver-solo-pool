# Live-Prüfungen (nur mit echter Bitcoin-Silver-Node auf Mainnet möglich)

Die Mining-Funktion ist **nicht als produktionsreif freigegeben**.

Reihenfolge nach dem Start der Node (synchron):
1. `scripts/gbt_dump.py`: zeigt die rohe Blockvorlage und ob der Pool sie versteht. **Ausgabe schicken**, falls etwas nicht passt.
2. `scripts/mainnet_proposal_check.py --address <deine Adresse>`: baut einen Block mit Nonce 0 und lässt die Node prüfen (nichts wird eingereicht). Erwartung „GÜLTIG"; die Gegenproben müssen abgelehnt werden.
3. Miner anschließen; Shares prüfen.

Aufruf auf dem Pi: `curl -s https://raw.githubusercontent.com/<OWNER>/bitcoinsilver-solo-pool/main/scripts/<skript>.py | docker exec -i <web-container> python - [--address <adresse>]`

| Offen | Status |
|---|---|
| Node-Bau aus dem Quellcode, amd64 und arm64 | Workflow „Node-Image“ (Ergebnis siehe CHANGELOG); Start auf dem Pi ungetestet |
| Vorlagenform, Coinbase (Auszahlung + Witness-Commitment), Blockannahme | Workflow „Regtest gegen echte Node“ (Ergebnis siehe CHANGELOG); Mainnet ungeprüft |
| Adress-Präfixe (`B…`, `3…`, `bs1…`) | aus dem Quellcode gelesen; Vergleich mit der Node durch `scripts/node_address_check.py` im Workflow; Taproot (`bs1p`) wird abgelehnt |
| Reife 200 | aus dem Quellcode gelesen (`COINBASE_MATURITY`), ungeprüft |
| Start des arm64-Binaries auf dem Pi 5 | ungetestet |
| Synchronisierung auf Mainnet, Peers, Dauer, Größe der Kette | ungetestet |
| Echter Blockfund | nicht erfolgt |
| Spätere Netz-Upgrades des Projekts | nicht berücksichtigt; ein Update des Pools kann nötig werden |
