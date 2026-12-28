# FilaSync – versioni da scaricare

**FilaSync** è il gestionale dei filamenti per stampa 3D di DiJo-Soft: magazzino delle bobine, consumi, stampanti e
lettori di tag NFC e codici a barre. L'edizione per Windows funziona in locale sul PC, senza account né server;
gratuita per uso privato, alle condizioni d'uso mostrate nell'installazione. Il codice non è pubblico.

Presentazione e download: **[dijo-soft.github.io/filasync](https://dijo-soft.github.io/filasync/)**.

Qui ci sono solo il programma compilato e l'elenco delle versioni che FilaSync legge per aggiornarsi da solo:

- **Versioni**: nelle [release](https://github.com/DiJo-Soft/filasync-rilasci/releases), ognuna con
  `FilaSync-Setup-<versione>.exe` per Windows 10 e 11 (64 bit). Il programma non ha ancora una firma digitale:
  al primo avvio Windows può mostrare l'avviso SmartScreen («Ulteriori informazioni» → «Esegui comunque»).
- **`versioni.json`**: elenco delle versioni **firmato** da DiJo-Soft (Ed25519). FilaSync installa un aggiornamento
  solo se la firma dell'elenco è giusta e il file ha la dimensione e l'impronta scritte lì.

Se FilaSync ti è utile puoi [sostenerne lo sviluppo](https://dijo-soft.github.io/sostieni/) con una donazione libera.

Le novità di ogni versione sono in [CHANGELOG.md](CHANGELOG.md).
