# Live-Prüfungen (nur mit echter Bitcoin-Silver-Node auf Mainnet möglich)

Die Mining-Funktion ist **nicht als produktionsreif freigegeben**.

## Im Mainnet gemeldet (Betreiber, Stand 2026-12-14)
- [x] **Echter Blockfund im Mainnet mit einem echten Miner.** Quelle: Meldung des Betreibers im Chat plus Foto der Blockhistorie im Dashboard (Höhe 247.879, gefunden 14.12.2026 03:04:57, Worker DeepDance1, Belohnung 25 BTCS). Den Hash haben wir nicht gegen einen Explorer geprüft.
- **Auszahlung:** Der Betreiber meldet, dass die Belohnung auf seiner Adresse „angekommen" ist. Das war rund 2,5 Stunden nach dem Fund, also weit vor der Reife (200 Blöcke × 300 s ≈ 17 Stunden). Gemeint ist daher vermutlich die in der Wallet sichtbare, noch **nicht ausgebbare** Belohnung. **Reife und Ausgeben sind noch nicht bestätigt** (frühestens am Abend des 14.12.2026).
- Dadurch sinngemäß mit erledigt (ohne Messwerte): Sync der Node auf dem Pi, Mainnet-Blockvorlage, Blockbau, Annahme durch die Node, Coinbase-Ausgabe mit der eingetragenen Adresse als Empfänger (laut Wallet-Meldung).
- Noch offen für diesen Pool: Reife nach 201 Bestätigungen und tatsächliches Ausgeben, Reorg-Verhalten, Langzeitbetrieb, Neustarts.
- Der Eintrag gilt nur für Bitcoin Silver, nicht für die anderen Pools.

Reihenfolge nach dem Start der Node (synchron):
1. `scripts/gbt_dump.py`: zeigt die rohe Blockvorlage und ob der Pool sie versteht. **Ausgabe schicken**, falls etwas nicht passt.
2. `scripts/mainnet_proposal_check.py --address <deine Adresse>`: baut einen Block mit Nonce 0 und lässt die Node prüfen (nichts wird eingereicht). Erwartung „GÜLTIG"; die Gegenproben müssen abgelehnt werden.
3. Miner anschließen; Shares prüfen.

Aufruf auf dem Pi: `curl -s https://raw.githubusercontent.com/<OWNER>/bitcoinsilver-solo-pool/main/scripts/<skript>.py | docker exec -i <web-container> python - [--address <adresse>]`

| Offen | Status |
|---|---|
| Node-Bau aus dem Quellcode, amd64 und arm64 | **im GitHub-Lauf gelungen** (v31.1.3, `--version`, Mainnet-Genesis stimmt); Start auf dem Pi ungetestet |
| Vorlagenform, Coinbase (Auszahlung + Witness-Commitment), Blockannahme | **im Regtest gegen die selbst gebaute echte Node geprüft** (3 Blöcke angenommen, Fehlerfälle abgelehnt); Mainnet ungeprüft |
| Adress-Präfixe (`B…`, `3…`, `bs1…`) | **an der echten Node gemessen** (`validateaddress`, gleiches Script); Taproot (`bs1p`) wird bewusst abgelehnt |
| Reife 200 | aus dem Quellcode gelesen (`COINBASE_MATURITY`), an der Node ungeprüft |
| Start des arm64-Binaries auf dem Pi 5 | ungetestet |
| Synchronisierung auf Mainnet, Peers, Dauer, Größe der Kette | ungetestet |
| Echter Blockfund | nicht erfolgt |
| Spätere Netz-Upgrades des Projekts | nicht berücksichtigt; ein Update des Pools kann nötig werden |
