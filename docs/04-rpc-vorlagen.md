# RPC und Blockvorlagen (Bitcoin Silver)

- `getblocktemplate` wird mit `{"rules":["segwit"]}` (plus `longpollid`) aufgerufen: Bitcoin Silver Core verlangt die Regel `segwit` wie Bitcoin Core (im Quellcode `rpc/mining.cpp` gelesen; an der laufenden Node noch nicht gemessen).
- `coinbasevalue` = Subvention + Gebühren. Bitcoin Silver hat laut Quellcode keine Pflichtausgaben: der gesamte `coinbasevalue` geht an die Auszahladresse. Nennt eine Vorlage doch welche (`coinbasetxn`), baut der Pool keinen Block („unsupported-coinbase-rule“).
- Pflicht-Outputs werden aus der Vorlage gelesen (siehe `06-coinbase.md`). Fehlen sie, meldet der Pool die Warnung `no-required-outputs`.
- Beträge müssen ganze Satoshi sein (1 BTCS = 100.000.000). Dezimalwerte werden abgelehnt, keine Einheiten werden geraten.
- Prüfung: `getblocktemplate` mit `{"mode":"proposal","data":<hex>}`; bei `submitblock` → `rejected` ohne Grund holt der Pool den Grund per Proposal.
- Block: 80-Byte-Header, Anzahl Transaktionen, Coinbase, Transaktionen. Keine Signatur, keine Witness-Daten.
- **Ungeprüft gegen eine echte Node:** Feldnamen und Form der Vorlage. Erster Test: `scripts/gbt_dump.py` (siehe `LIVE-CHECKS.md`).
