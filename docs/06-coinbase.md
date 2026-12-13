# Coinbase und Auszahladresse (Bitcoin Silver)

## Auszahladresse
Base58 `B…` (P2PKH, Versionsbyte 26) oder `3…` (P2SH) und Bech32 `bs1q…` (P2WPKH/P2WSH); Test `tb1…`, Regtest `bcrt1…`. Taproot (`bs1p…`) wird abgelehnt, solange es nicht geprüft ist. Adressen anderer Coins (auch Bitcoin `1…` und `bc1…`) werden abgelehnt. Die Parameter stammen aus dem gelesenen Quellcode; der Vergleich mit der echten Node (`scripts/node_address_check.py`) läuft im GitHub-Workflow.

Im Miner lautet der Benutzername `<Adresse>.<Workername>`, z. B. `bs1q…xyz.worker1`.

## Coinbase-Aufbau
Transaktionsversion 2, ein Input (BIP34-Höhe, Pool-Tag `/btcs-solo/`, Extranonce), zwei Outputs: **dein Anteil = der ganze `coinbasevalue`** (Subvention plus Gebühren) und das Witness-Commitment (Wert 0); die Coinbase steht mit Witness im Block (Segwit ist aktiv).

## Keine Pflicht-Outputs
Laut gelesenem Quellcode (`node/miner.cpp`, Tag version31.1.3): Die Coinbase eines Blocks hat nur die Auszahlung und das Witness-Commitment. Das Dashboard zeigt „Dein Anteil bei einem Blockfund“ gleich der gesamten Belohnung. Falls ein künftiges Netz-Upgrade Pflichtausgaben einführt, erkennt der Pool das an `coinbasetxn` in der Vorlage und baut dann **keinen** Block, statt einen ungültigen zu bauen.

## Gemessen und angenommen
- Aus dem Quellcode gelesen, **noch nicht** an einer laufenden Node gemessen: Blockbau mit Pool-Coinbase (Tx-Version 2, Auszahlung + Witness-Commitment).
- Ungeprüft: Reife 200 Blöcke (`COINBASE_MATURITY = 200`, Konsensregel der Node, im Quellcode gelesen).
Ein Block gilt erst als „funktioniert“, wenn der Regtest-Lauf, `mainnet_proposal_check.py` und danach ein echter Fund bestätigt sind.
