# Archivio sigle TV italiane

Un archivio consultabile delle sigle della televisione italiana: cartoni, telefilm e fiction, soap e telenovele, varietà, TV dei ragazzi. La pagina è un televisore degli anni Ottanta: i tasti dei canali sono le categorie.

**Sito:** https://nouv84.github.io/sigle-tv/

Si cerca per titolo e si sfoglia per cantante, autore, anno o programma. Ogni scheda riporta i crediti, la fonte e i link per ascoltare la sigla e trovarne il testo. I testi delle canzoni non sono riprodotti, perché protetti dal diritto d'autore.

Autori e interpreti hanno una pagina con anni e collaborazioni.

Ogni pagina ha un suo indirizzo: `#sigla/titolo/programma`, `#autori/nome`, `#cantanti/nome`, `#anni/1983`, `#programmi/nome`.

## File

- `index.html`: tutta la pagina (HTML, CSS e JavaScript, senza compilazione)
- `sigle.json`: i dati, una sigla per riga

Per provarlo sul computer serve un piccolo server, perché la pagina carica `sigle.json`:

```bash
python3 -m http.server 8000
```

Poi apri http://localhost:8000.

## Campi di `sigle.json`

| Campo | Contenuto |
|---|---|
| `t` | titolo |
| `p` | programma |
| `y` | anno della canzone o della prima edizione |
| `s`, `si` | interprete, come testo e come elenco |
| `l`, `m` | autori del testo e della musica |
| `j` | firma congiunta, quando la fonte non distingue i ruoli |
| `au` | autori usati per l'indice |
| `r` | arrangiamento |
| `a`, `d` | disco, anno del disco |
| `k` | note |
| `c` | categoria: `c` cartoni, `t` telefilm e fiction, `v` varietà, `s` soap, `r` ragazzi ed eventi |
| `ic` | copertina su Deezer: immagine, brano, album |
| `ip` | immagine del programma e voce di Wikipedia |
| `f`, `u`, `w` | fonte della scheda |
| `o` | titolo precedente, per non perdere le preferite |

## Immagini

Non sono copiate qui: la pagina le carica da Deezer (copertine) e da Wikipedia (programmi). I diritti restano ai titolari.

## Fonti

Le sigle originali giapponesi dei cartoni andati in onda sulle TV italiane, e la rete e la data della messa in onda in Italia di cartoni, telefilm, soap, varietà e programmi per ragazzi, vengono dalle voci di Wikipedia in italiano; una parte degli autori e degli anni viene da [Wikidata](https://www.wikidata.org) (CC0).

I dati vengono soprattutto da Wikipedia (testi con licenza CC BY-SA 4.0), e poi da Discogs, dal catalogo SBN, da MusicBrainz e dai crediti che le etichette pubblicano su YouTube. Molte sigle dei cartoni, dei telefilm e dei programmi per ragazzi vengono dalla [Tana delle Sigle](https://tds.sigletv.net/), citata con un link in ogni scheda che ne riprende i crediti. Le sigle dei cartoni più recenti vengono dagli articoli di [Radio Animati](https://radioanimati.it/category/news/). Le sigle di telenovelas, soap opera e molti telefilm vengono dalle schede di [AntonioGenna.net](https://www.antoniogenna.net/doppiaggio/doppiaggio.htm). L'archivio non è completo: «non trovato» indica un dato cercato senza risultato.

Il file `programmi.json` contiene la scheda di ogni programma (conduzione, interpreti, regia, genere, produzione e altro), ricavata dalle voci di Wikipedia in italiano (CC BY-SA) e, dove la voce manca, da Wikidata (CC0).
