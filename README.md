<p align="center"><img src="assets/scuba-dive.png" width="128" alt=""></p>
<h1 align="center">Scuba Dive</h1>
<p align="center">Un assistente per Mac che ti mostra dove cliccare o esegue i passaggi per te.</p>
<p align="center"><a href="https://github.com/bernindo/scuba-dive/releases/latest/download/ScubaDive.dmg"><strong>Scarica Scuba Dive per Mac</strong></a> · <a href="https://github.com/bernindo/scuba-dive/releases/latest">Note di versione e SHA-256</a></p>

## Prima prova

Serve un Mac con chip Apple Silicon e macOS 14 o successivo. L’app è in inglese e include il runtime Python.

1. Apri il DMG, trascina **ScubaDive** in Applicazioni e avviala da lì.
2. Scegli **See it work first** per provare un comando simulato senza chiavi API o permessi.
3. Per usare lo schermo reale, scegli il modello e leggi quali dati riceverà prima di accettare. I provider esterni possono applicare costi.
4. In modalità **Guide** l’assistente indica dove cliccare. In **Background** può agire per te. Premi **Esc due volte** per fermarlo.

La build ha una firma ad hoc e Apple non l’ha notarizzata. macOS potrebbe bloccarne l’apertura. Scaricala solo da questa repository e confronta il risultato di `shasum -a 256 ~/Downloads/ScubaDive.dmg` con il file SHA256SUMS della release.

<p align="center"><img src="assets/scuba-practice.png" width="520" alt="Simulazione della ricerca nella schermata di prova di Scuba Dive"></p>

## Sviluppo

Con Swift 6, gli strumenti da riga di comando di Xcode e Python 3.11 o successivo puoi compilare una copia locale.

```sh
git clone https://github.com/bernindo/scuba-dive.git
cd scuba-dive
make app-adhoc
make open
```

Per creare e verificare il pacchetto autonomo esegui `scripts/build_dmg.sh --check`.

## Il progetto

Come [Skydive di OpenAI](https://community.openai.com/t/meet-skydive-use-your-computer-at-the-speed-of-thought/1431315), Scuba Dive permette di controllare il Mac con la voce o con istruzioni scritte. In Scuba Dive puoi scegliere il modello e provare i comandi in una simulazione prima di dare accesso allo schermo.

### Crediti

Scuba Dive è una versione per macOS personalizzata da [@bernindo](https://github.com/bernindo) a partire da [Freefall](https://github.com/walidboulanouar/freefall/tree/67d375713405aab12cea4bc5eadab121d822af71), distribuito con [licenza MIT](LICENSE). Questa versione ha una nuova icona, temi chiaro e scuro, un identificativo macOS dedicato e archivi separati per impostazioni e chiavi.

I moduli interni, la CLI `freefall`, i benchmark, il sito storico in `docs/` e i client sperimentali Windows e Linux conservano i riferimenti al progetto originale. La distribuzione Scuba Dive riguarda solo macOS. Per gli aggiornamenti usa le release di questa repository.
