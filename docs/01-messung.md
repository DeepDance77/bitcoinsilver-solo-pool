# Quellenlage Bitcoin Silver Core (Tag version31.1.3)

**Stand:** Die Tabelle unten stammt aus dem **gelesenen Quellcode** (`bitcoin-silver/core`, Tag `version31.1.3`, Commit `f9012dd10790de5becfcd5714cea2120f7fff0b2`, 3. Sep 2026). Der Abschnitt „Im GitHub-Lauf gemessen“ darunter zeigt, was die Workflows „Node-Image“ und „Regtest gegen echte Node“ an der **selbst gebauten Node** bestätigt haben.

| Punkt | Wert laut Quellcode (`src/kernel/chainparams.cpp`, `validation.cpp`, `consensus/consensus.h`, `rpc/mining.cpp`) |
|---|---|
| Lizenz | MIT (Datei `COPYING` im Repository) |
| Basis | Bitcoin Core 31.1 (laut Release-Hinweis zu v31.1.0), CMake-Bau |
| Programme | `bitcoinsilverd`, `bitcoinsilver-cli` (Ausgabenamen der CMake-Ziele `bitcoind` und `bitcoin-cli`) |
| Algorithmus | SHA-256d (Standard-Blockhash `HashWriter << Header`) |
| Blockzeit | 300 s (`nPowTargetSpacing`), Zeitfenster der Anpassung 1,5 h (`nPowTargetTimespan`) |
| Ports | P2P 10566, RPC 10568 (Mainnet) |
| Adressen Mainnet | P2PKH Versionsbyte `0x1A` (beginnt mit `B`), P2SH `0x05` (`3…`), Bech32-Präfix `bs` |
| Adressen Test/Regtest | wie Bitcoin: `111`/`196`, Präfix `tb` bzw. `bcrt` |
| SegWit / Taproot | von Höhe 0 an aktiv (`SegwitHeight = 0`, Taproot `ALWAYS_ACTIVE`) |
| Belohnung | 50 BTCS, halbiert alle 210.000 Blöcke; Block 1 zahlt 470.000 BTCS (Initial Security Fund) |
| Coinbase-Reife | `COINBASE_MATURITY = 200` (Bitcoin: 100) |
| Coinbase im Blockbau | `node/miner.cpp`: ein Output mit der gesamten Belohnung, plus Witness-Commitment; keine Pflichtausgaben (Konsensregel: nur `bad-cb-amount`, wenn zu viel gezahlt wird) |
| `getblocktemplate` | verlangt `{"rules":["segwit"]}` (wie Bitcoin Core) |
| Seeds | `213.165.83.94`, `78.138.45.19`, `109.205.181.171`, `seednode.bitcoinsilver.eu`, `sha256-mining.go.ro` |
| Fertige Binaries | nur x86_64-Linux und Win64, **kein ARM64** (deshalb Bau aus dem Quellcode) |

**Netzwerk (Webquellen, schwankend, nicht gemessen):** Hashrate ca. 1,2 bis 1,8 PH/s, Difficulty ca. 92 bis 120 Mio., Höhe ca. 230.000, aktuelle Belohnung 25 BTCS, Preis um 0,01 US-Dollar. Das README des Projekts nennt eine Difficulty-Anpassung „alle ~96 Blöcke“, im Code stehen 1,5 h = 18 Blöcke; der Pool liest die Difficulty immer aus der Blockvorlage und rechnet nichts davon selbst aus.

## Im GitHub-Lauf gemessen (Node aus dem Quellcode gebaut, 13. Dez 2026)
- Der Bau gelingt auf **amd64 und arm64** (nativer ARM-Runner). `bitcoinsilverd --version`: „BitcoinSilver daemon version v31.1.3“, Unterversion `/BitcoinSilver:31.1.3/`, Protokoll 70016. Alle Bibliotheken werden im Runtime-Image gefunden (amd64 geprüft).
- Mainnet offline gestartet: Kette `main`, Genesis-Hash `00000ea8e97e04892a03df35947ff0c4df705723f5b18be7cc6456ed16e9788e` (gleich dem Wert im Quellcode).
- **Adressen:** `scripts/node_address_check.py` fragt `validateaddress` der echten Node ab und vergleicht mit dem Pool. Ergebnis: `B…` (Version 26), `3…`, `bs1q…` (P2WPKH und P2WSH) werden von Node UND Pool akzeptiert und ergeben dasselbe Auszahlscript; Taproot `bs1p…` akzeptiert die Node, der Pool lehnt es bewusst ab; Bitcoin-Adressen (`1…`, `bc1q…`) und DigiByte-Stil `D…` lehnen Node und Pool ab.
- **Regtest mit zwei verbundenen echten Nodes (amd64):** Der Pool hat mit dem Testminer **drei Blöcke** gefunden; die Node hat sie angenommen (Höhen 1 bis 3, Hash, Nonce, nBits, Merkle-Wurzel, Zeit und Auszahlscript stimmen). Die Fehlerfälle (veränderte Coinbase/Merkle-Wurzel, falsche Nonce, unbekannter Job) wurden abgelehnt, die Blockhöhe blieb unverändert. Der Regtest läuft mit sehr leichtem Ziel (`nBits 207fffff`), nicht mit dem Mainnet-Ziel.

## Nicht gemessen
Mainnet-Blockbau (`getblocktemplate` auf der synchronisierten Mainnet-Node), Peers und Synchronisierung auf Mainnet, Start und Dauer auf dem Raspberry Pi 5, Größe der Kette, Coinbase-Reife 200 an der Node, Verhalten bei Reorgs, echter Blockfund mit einem Miner.
