# I2ETools

Strumenti formativi INNOV2E sull'intelligenza artificiale: guide, mappe e
banchi di prova interattivi. Ogni pagina è un file HTML che funziona anche
offline; le poche che mostrano immagini le prendono da `img/`.

Sito pubblicato con GitHub Pages dal ramo `main`:
<https://innov2e.github.io/I2ETools/>

Uso consentito con citazione della fonte. Vietata la rivendita.

## Struttura

```text
index.html          catalogo del sito (generato)
manifest.json       elenco delle pagine: temi, titoli, indirizzi, date (non pubblicato)
_config.yml         configurazione di GitHub Pages: cosa non pubblicare
fondamenti/         che cosa è un sistema di AI, come si classifica, da dove viene
alfabetizzazione/   il corso: prompt, contesto, normativa
guide/              materiale operativo da usare sul lavoro
copilot/            Microsoft 365 Copilot in pratica: le pagine da usare
                    con Copilot aperto
bmad/               che cos'è BMAD, come si installa, come si usa
strumenti/          banchi di prova interattivi, estratti dai corsi
img/                immagini usate dalle pagine, una sottocartella per argomento
  copilot/          catture animate dell'interfaccia di Copilot (GIF)
tools/              script di costruzione e verifica (non pubblicati)
```

In `copilot/` ci sono le pagine da usare con Copilot aperto:

- `interfaccia-copilot-a.html` e `interfaccia-copilot-b.html`: due versioni
  della lezione sull'interfaccia (menu laterale, menu + della chat,
  impostazioni). Nel menu del sito sono «Interfaccia A» e «Interfaccia B».
- `palestra-prompt-copilot.html`: la palestra del prompt con Copilot,
  lezioni BA4 e BA5. È la parte pratica di
  `alfabetizzazione/prompt-engineering-struttura.html`.
- `memoria-copilot.html`: i quattro luoghi della memoria cercati
  nell'interfaccia di Copilot. È la parte pratica di
  `alfabetizzazione/memoria-e-contesto-ai.html`.
  Carica le immagini da `img/copilot/` con il percorso scritto in
  `IMG_DIR`; quelle non ancora presenti appaiono come segnaposto.
- `prompt-gallery.html`: guida operativa alla Prompt Gallery.
- `prompt-gallery-a.html`: lezione sulla Prompt Gallery, con 8 esercizi
  sui documenti di Velmora e una verifica finale.

Le immagini sono pubblicate su GitHub Pages come il resto del sito.
Una pagina le richiama con un percorso relativo alla propria cartella,
per esempio `../img/copilot/`.

Le cartelle delle pagine corrispondono ai temi del manifest. Una pagina
nuova va nella cartella del suo tema e va dichiarata in `manifest.json`
con il suo `indirizzo`, cioè il percorso relativo alla radice.

### Fuori da git

Queste cartelle esistono solo in locale o nel repository privato
`I2ETools-riservato`, e `.gitignore` le esclude:

- `docenti`: collegamento a `I2ETools-riservato/docenti`, con le copie
  delle pagine per chi conduce l'aula (`*.docente.html`).
- `regia`: collegamento a `I2ETools-riservato/regia`, con le note di regia.
- `private/`: materiale privato, a qualsiasi livello si trovi. In radice
  fa da transito per le pagine scritte a mano prima di inserirle nel
  progetto. `verifica.py` non la controlla.
- `_bmad/`, `_bmad-output/` (tranne `planning-artifacts/`), `.claude/`:
  strumenti di lavoro locali.

### Fuori da GitHub Pages

Il sito è costruito con Jekyll, che non pubblica le cartelle il cui nome
inizia con `_` (`_bmad-output/`, `_config.yml`). Il resto da non pubblicare
è elencato in `exclude` dentro `_config.yml`:

- `README.md`
- `tools/`
- `manifest.json`: le pagine sono generate da lì e nessuna lo carica.

Un file aggiunto al repository finisce online se non è in questo elenco.
Per tenerne fuori uno nuovo, aggiungilo a `exclude`.

## Script

Da lanciare dalla radice del repository.

| Comando | Che cosa fa |
| --- | --- |
| `python3 tools/costruisci-sito.py` | Rigenera navigazione, catalogo e mappa da `manifest.json`. Con `--verifica` dice cosa cambierebbe senza scrivere. |
| `python3 tools/verifica.py` | Controlla che ogni pagina mantenga le promesse del sito: niente risorse esterne, navigazione allineata, indice nelle pagine lunghe. |
| `python3 tools/estrai-tool.py [id …]` | Estrae uno strumento da un corso del repository privato e lo pubblica in `strumenti/`. Con `--tutti` rifà anche quelli già presenti. |
| `python3 tools/costruisci-aula.py [pagina]` | Costruisce in `docenti/` la copia per chi conduce, unendo la pagina pubblica e le note di `regia/`. Non sovrascrive le copie scritte a mano. |
| `python3 tools/regia-server.py` | Apre il pannello locale per scrivere le note di regia e ricostruire le copie docente. |

Dopo aver aggiunto, spostato o rinominato una pagina:

1. aggiorna `manifest.json`;
2. lancia `python3 tools/costruisci-sito.py`;
3. lancia `python3 tools/verifica.py` e correggi finché non risulta conforme.
