---
name: scroll-world-keyframes
description: >
  Variante della skill scroll-world per landing con video comandato dallo scroll, costruita
  a keyframe fissi: prima si generano e si approvano tutti i fotogrammi chiave come
  storyboard, poi ogni tratto video viene generato da solo tra due keyframe (primo e ultimo
  fotogramma fissati), senza catena e senza bozze. Sul telefono il volo gira come sequenze
  di immagini, dietro una schermata di caricamento. Usala quando l'utente vuole vedere e
  approvare le scene prima di spendere, vuole un costo noto in anticipo o non vuole pagare
  due volte (bozze + finali), o quando chiede la procedura SPW95 «Il tracciato». Per il
  metodo predefinito a catena usa la skill scroll-world.
allowed-tools: Bash, Read, Write, Edit, AskUserQuestion, Skill
---

# scroll-world-keyframes

Una landing in cui lo scroll comanda una camera che vola in avanti attraverso N scene. È la
procedura usata per SPW95 «Il tracciato» (14 dicembre 2026: 5 tratti, MiniMax H3 in 2K,
4,16 $, ogni tratto riuscito al primo tentativo).

**Differenza dalla skill `scroll-world`.** Lì ogni tratto parte dall'ultimo fotogramma vero
del precedente, quindi le giunture sono identiche al pixel, ma i tratti vanno generati uno
dopo l'altro e di solito si passa da una bozza. Qui ogni giuntura è un keyframe approvato
prima: due render diversi arrivano sulla stessa immagine, quindi la giuntura è vicinissima
ma non identica, e una dissolvenza breve la copre.

| | Catena (`scroll-world`) | Keyframe fissi (questa skill) |
|---|---|---|
| Controllo delle scene | si vede il risultato solo dopo i video | storyboard approvato prima di spendere |
| Costo | stimato, con bozza + finale | noto in anticipo: tratti × secondi × tariffa, rifacimenti a parte |
| Giunture | identiche al pixel | circa 1 % di scarto medio su SPW95, invisibile allo scroll |
| Ordine | in sequenza | tratti indipendenti, uno si rifà senza toccare gli altri |
| Camera | tutti gli stili di `scroll-world` | solo volo in avanti continuo (anche con un unico angolo fisso per tutto il volo), niente «isole» con passaggi |

Se l'utente ha chiesto il volo a «isole» (architettura B di `scroll-world`, tuffi più
passaggi aerei), questa variante non lo fa: diglielo e chiedi conferma prima di partire.

Script e comandi: `references/pipeline.md`. Prompt: `references/prompts.md`. Motore:
`references/scrub-engine.js`. Pagina di partenza: `references/index-template.html`.

---

## Passo 0 — Strumenti

1. **ffmpeg / ffprobe** e **Python 3 con Pillow**.
2. **Immagini dei keyframe**: Codex CLI con login ChatGPT (`codex login status`), cioè il
   generatore `image_gen` sull'abbonamento, oppure Higgsfield `gpt_image_2` a crediti. Un
   solo generatore per tutti i keyframe.
3. **Modello video** che accetti primo e ultimo fotogramma:
   - **MiniMax H3** (API diretta, quello usato su SPW95). Serve una chiave API con credito
     API: i crediti dell'app non valgono. Se la chiave sta in 1Password serve la CLI `op`.
     Controlla che il riferimento funzioni senza stamparla:
     `op run --env-file=.env -- sh -c 'test -n "$MINIMAX_API_KEY" && echo ok'`.
     Mai `op read` né `op item get --reveal`: stampano il segreto.
   - **Seedance 2.0** via Monid o Higgsfield, come nella skill `scroll-world` (Passo 4,
     backend Monid): stesso flusso, con `first_frame` e `last_frame`.
4. Su macOS la shell è bash 3.2 e quella interattiva è zsh: gli script con array si lanciano
   sempre con `bash script.sh`.

---

## Passo 1 — Intervista e budget

Chiedi tutto prima di generare qualsiasi immagine:

1. **Soggetto, marchio, palette, tono**, e le **scene** nell'ordine del volo: N scene →
   N tratti → N+1 keyframe (K0 è l'apertura, KN l'arrivo con la call to action). Per ogni
   scena: etichetta, headline, una riga di testo.
2. **Stile visivo**: diventa il preambolo di stile, identico parola per parola in ogni
   prompt di keyframe (`references/prompts.md`).
3. **Telefono, subito e con il costo.** Due strade:
   - **catena nativa 9:16 (consigliata)**: un secondo set di keyframe in verticale e N
     tratti 9:16, cioè circa il doppio della spesa video;
   - **ritaglio panoramico del 16:9**: nessuna generazione in più, ma il telefono vede solo
     una striscia verticale che segue il soggetto. Serve l'ok esplicito dell'utente.
   In ogni caso sul telefono il volo gira come sequenze di immagini (Passo 6). Se si
   decide dopo aver generato i tratti 16:9, resta solo il ritaglio: per questo si chiede
   adesso.
4. **Modello e risoluzione**, con il totale calcolato:
   - MiniMax H3 2K: 0,13 $/s (un tratto da 6 s = 0,78 $). 768P: 0,08 $/s. Niente 1080p.
     480P esiste solo su H3-Highspeed e H3-Lite, che sono modelli diversi: non mescolarli
     con H3 nello stesso volo.
   - Seedance 2.0: costi nella skill `scroll-world`, Passo 1.7.
   - Totale = somma delle durate × tariffa, più un margine per i rifacimenti (circa 15 %).
     Raddoppia la parte video se c'è la catena 9:16.
5. **Durate**: 6 s per i tratti di passaggio, 8 s per l'arrivo (su SPW95: 32 s in tutto).

Niente bozze: ogni tratto è già il finale. Il momento per cambiare idea è lo storyboard
(Passo 2), che non costa video.

---

## Passo 2 — Keyframe e storyboard

1. **K0**: può essere un'immagine che esiste già (la hero del prodotto). Prima pulisci le
   scritte che non devono animarsi, poi portala in PNG alla dimensione degli altri
   keyframe (§1).
2. **K1…KN**: stesso generatore, stesso preambolo, stesso formato 16:9 e stessa dimensione
   per tutti (su SPW95 1672×941 da Codex). Genera ognuno usando come riferimento di stile
   un keyframe già approvato: con la procedura Codex dell'utente se ce l'ha, altrimenti con
   il comando di `references/pipeline.md` §1. Prima prepara le variabili (§0).
3. **Ogni keyframe è uno stato di arrivo**: il tratto che ci arriva e quello che ne parte
   ci devono passare in avanti. La composizione deve lasciare spazio a «cosa c'è dopo»
   (una linea, un sentiero, un'apertura che prosegue).
4. **Storyboard**: metti tutti i keyframe in un unico foglio (§1) e fallo approvare.
   Diglielo in chiaro: da qui in poi ogni cambio di scena costa video.
5. Se c'è la catena 9:16, rifai i keyframe in verticale con gli stessi prompt e fai
   approvare anche quel foglio.

---

## Passo 3 — Tratti video

Tratto *i* = primo fotogramma K(i−1), ultimo fotogramma K(i).

- **Prompt**: le due clausole di continuità, parola per parola, e in mezzo un solo
  movimento di camera che porta dal primo stato all'ultimo (`references/prompts.md`). Con
  H3 si usa il suo formato per primo e ultimo fotogramma (FL2VA, dalla guida ufficiale). Mai una camera che arretra (`Pull Out`): alla giuntura
  sembrerebbe un riavvolgimento.
- **Audio spento**: H3 ha `generate_audio` attivo per default, va mandato `false`.
- **Uno alla volta se la chiave passa da 1Password**: `op run` può chiedere Touch ID a ogni
  avvio e lo sblocco può scadere tra un tratto e l'altro. Avvisa l'utente prima di ogni
  tratto, oppure lanciali di fila mentre è al Mac. Se la richiesta va in timeout non parte
  nulla e non si paga nulla.
- **Mai rilanciare un tratto già inviato**: se lo script si interrompe dopo l'invio,
  riprendi il task con `--task <id>` (§2). Un nuovo invio paga di nuovo.
- **Scarica subito il video**: gli URL scadono.
- Script H3 completo: `references/pipeline.md` §2a. Per Seedance: l'adattatore di §2b,
  che usa le funzioni Monid della skill originale.
- Con la catena 9:16 si generano anche i tratti verticali, dai keyframe verticali.

---

## Passo 4 — Controllo delle giunture

Prima di codificare, per ogni giuntura confronta l'ultimo fotogramma del tratto *i* con il
primo del tratto *i+1* (script in §3):

1. **Composizione**: stessi oggetti, stessa inquadratura. Se un tratto è arrivato altrove
   (oggetto spostato, scena diversa, camera girata), rifallo con gli stessi keyframe e lo
   stesso prompt.
2. **Scarto medio**: su SPW95 lo script misura 0,8–1,2 % e allo scroll non si vede. Sopra
   il 3 % guarda con attenzione e mostra la coppia all'utente.
3. Annota i numeri: vanno nel resoconto finale.

---

## Passo 5 — Codifica desktop

Una clip per tratto, 1920 di larghezza anche se la sorgente è 2K (le clip 2K sono troppo
pesanti da scorrere), crf 20, GOP 8, leggero `unsharp`, senza audio, `faststart`. Poster =
primo fotogramma di ogni clip in webp. Comandi in §4.

---

## Passo 6 — Telefono: sequenze di immagini

**Perché non i video.** Su SPW95, con cinque video comandati dallo scroll:
- nell'app Claude su iPhone un video partiva solo dopo un tocco vero sullo schermo;
- su iPhone i primi tratti andavano e gli ultimi due si bloccavano.
Con le sequenze di immagini e il precaricamento la pagina ha funzionato su iPhone in
Safari.

**Cosa si fa** (§5):
1. **Sorgente verticale**: le clip della catena 9:16, oppure il ritaglio panoramico
   approvato, con le posizioni scelte in modo che a ogni giuntura il ritaglio sia nello
   stesso punto. Codifica 720×1280, poster verticale dal primo fotogramma.
2. **Fogli di fotogrammi**: tutti i fotogrammi, 540×960, 10 per foglio (5×2), webp.
   Il numero di fotogrammi va letto con ffprobe: H3 ha restituito 158 fotogrammi per
   6 s richiesti. Su SPW95 i fogli pesano 13 MB per 32 s, quanto le clip `-m.mp4`.
3. **Collegamento**: ogni scena ha `seqMobile: { base, count, per: 10, cols: 5 }`. Il motore
   disegna un fotogramma alla volta su un canvas, **senza dissolvenza tra fotogrammi**:
   con la dissolvenza, nei movimenti veloci le scritte si vedevano doppie. La fluidità viene
   dallo scroll ammorbidito e dall'avere tutti i fotogrammi. Se i fogli non si caricano,
   la scena torna al video.
4. Su desktop restano i video.

---

## Passo 7 — Montare la pagina

Copia `references/index-template.html` (rinominalo `index.html`) e
`references/scrub-engine.js` nella cartella del sito, accanto ad `assets/`. La pagina
carica i file con `fetch`, quindi va servita via HTTP, non aperta come file:
`python3 -m http.server 8000` dalla cartella del sito.

- **Una sezione per tratto**, `connectors: []`, `crossfade: 0.04`. Per ogni sezione:
  `clip`, `still`, `clipMobile`, `stillMobile`, `seqMobile`, testi. Ritmo: `linger` 0.2–0.25
  sulle scene di passaggio, `scroll` più alto sull'arrivo (SPW95: 1.8).
- **Schermata di caricamento**: scarica prima tutto (clip su desktop, fogli sul telefono),
  tre file alla volta nell'ordine del volo, mostra l'avanzamento, poi monta il volo. Dopo
  9 s compare «Entra subito»: non partono altri download e il resto arriva su richiesta. Su
  SPW95 l'avanzamento era la linea del marchio che si disegna, con la percentuale.
  Precarica tutto solo fino a circa 40 MB; oltre, metti `PRELOAD_SECTIONS` a 2 o 3 nella
  pagina (precarica solo i primi tratti).
- **Avvio dal nero**: dopo il caricamento la prima scena sale dal nero. Pensato per pagine
  a fondo scuro; su fondo chiaro decidi con l'utente.
- **Testi sul telefono**: solo la headline, più piccola. Etichetta, riga e tag restano su
  desktop.
- Tema: variabili CSS `--sw-*` (vedi l'intestazione del motore). La pagina di partenza è
  scura e ha già le regole che tengono leggibili pulsanti, menu ed etichette; se cambi i
  colori, controlla che i pulsanti restino leggibili.

---

## Passo 8 — Verifiche (prima di dire che è finito)

Con Playwright (o un browser senza interfaccia) sulla pagina servita in HTTP:

1. **Giunture sulla pagina**: schermate subito prima e subito dopo ogni giuntura, non a
   metà scena. Console senza errori.
2. **Desktop**: 1440×900, lo scroll muove la clip, nessuna scena ferma.
3. **Telefono emulato**: 390×844 con tocco, CPU rallentata 4–6× (in Chromium:
   `Emulation.setCPUThrottlingRate` via CDP), scroll veloce fino all'ultima scena, nessuno
   scorrimento orizzontale.
   Controlla che usi il canvas (non il video), che non ci siano immagini doppie e che,
   tornando su, le scene rilasciate si ridisegnino.
4. **Movimento ridotto** (`prefers-reduced-motion`): solo immagini ferme, la schermata di
   caricamento salta subito alla pagina.
5. **iPhone vero**: pubblica un'anteprima raggiungibile dal telefono (artifact privato o
   anteprima del deploy) e chiedi all'utente di scorrere fino all'ultima scena in Safari
   **e** nell'app da cui il link verrà aperto (l'app Claude per un'anteprima privata). Su SPW95
   il telefono emulato funzionava, quello vero no: questa prova non si salta.
6. **Resoconto**: costo per tratto e totale, scarti delle giunture, peso desktop e
   telefono, e se sul telefono c'è la catena 9:16 o il ritaglio.

---

## Errori noti

- **Il video sul telefono parte solo dopo un tocco** (visto nell'app Claude) → valgono
  solo touchend, pointerup e click, non touchstart. Il motore riprova a ogni tocco, ma per
  un volo intero usa le sequenze di immagini.
- **Gli ultimi tratti si bloccano sul telefono** → sequenze di immagini più
  precaricamento.
- **Scritte doppie nello scroll veloce** → c'era una dissolvenza tra fotogrammi. Un
  fotogramma alla volta.
- **La giuntura scatta** → un tratto è arrivato vicino al keyframe ma non sopra: rifai
  quello. Se deve essere identica al pixel, usa la catena di `scroll-world`.
- **H3 restituisce un `task_id` ma nessun video** → le immagini vengono controllate dopo
  l'invio. Segui il task fino a `succeeded` o `failed` e leggi l'errore.
- **Codici di errore H3**: 1004/401 chiave sbagliata (controlla il riferimento `op://`),
  1008/402 credito API esaurito, 1026/422 contenuto sensibile (riformula), 1002/429 troppe
  richieste (aspetta), 2013/400 parametri non validi, 1000/500 riprova.
- **Touch ID scaduto** → il tratto non è partito e non è stato pagato: rilancia con
  l'utente al Mac.
- **Array sballati in zsh** → gli script con array vanno lanciati con `bash`.

## Riferimenti

- `references/pipeline.md` — §1 keyframe e storyboard, §2 script H3, §3 controllo delle
  giunture, §4 codifica desktop, §5 telefono (ritaglio, fogli di fotogrammi).
- `references/prompts.md` — preambolo di stile, prompt dei keyframe, prompt dei tratti
  (generico e H3).
- `references/scrub-engine.js` — il motore di `scroll-world` con `seqMobile`, `resolve`
  per i file precaricati e l'attivazione dei video a ogni tocco.
- `references/index-template.html` — pagina di partenza con schermata di caricamento,
  avvio dal nero e testi ridotti sul telefono.
