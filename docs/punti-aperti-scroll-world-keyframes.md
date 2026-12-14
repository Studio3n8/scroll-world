# Punti aperti — skill scroll-world-keyframes

Nota di lavoro, fuori dalla skill. Da leggere all'inizio del prossimo lavoro con
`scroll-world-keyframes`: verificare quali punti riguardano quella landing, sistemarli e
provarli, poi toglierli da qui.

Origine: review indipendente (modello Fable) della procedura SPW95, 14/12/2026. Lasciati
aperti perché toccano il motore della pagina verificata su iPhone (vanno riprovati su un
telefono vero) oppure sono funzioni nuove.

## Motore (`skills/scroll-world-keyframes/references/scrub-engine.js`)

1. **Lampo dell'ultimo fotogramma mentre i fogli caricano.** `loadSeq` scarica prima il
   primo e l'ultimo foglio e disegna il fotogramma caricato più vicino: se all'inizio di un
   tratto arriva prima l'ultimo foglio, per un istante si vede la fine. Raro con la
   schermata di caricamento. Correzione: limitare la distanza della ricerca, o aspettare il
   foglio che contiene il fotogramma richiesto.
2. **La pausa può annullare l'attivazione al tocco.** In `loadeddata` il video viene messo in
   pausa anche mentre l'attivazione è in corso; il nuovo tentativo arriva fuori dal tocco.
   Conta poco se sul telefono si usano le sequenze. Correzione: niente pausa mentre
   `v._priming`.
3. **Piccolo scatto alla prima apertura di ogni foglio.** Ogni foglio 2700×1920 viene
   decodificato al primo `drawImage`. Correzione: `await im.decode()` prima di registrare i
   fotogrammi.
4. **File precaricati tenuti due volte in memoria.** La schermata di caricamento tiene il suo
   blob e il motore ne crea un secondo leggendo l'URL `blob:`. Innocuo a 13–24 MB.
   Correzione: usare direttamente l'URL `blob:` come `v.src`.

## Pagina di partenza (`index-template.html`)

5. **Avvio dal nero su fondo chiaro.** Su un tema chiaro la scena sale dal colore della
   pagina attraverso un velo scuro. Da decidere caso per caso: solo `brightness(0)` per
   partire davvero dal nero, oppure nessuna dissolvenza.

## Procedura

6. **Comando dei keyframe con riferimento.** Il comando Codex in `pipeline.md` §1 (16:9 con
   un keyframe vicino come riferimento) non è stato ancora provato in questa forma: su SPW95
   i keyframe sono stati fatti con la procedura Codex dell'utente. Provarlo e correggerlo.
7. **H3 nella catena.** MiniMax H3 è stato usato solo a keyframe fissi. Prima di usarlo nella
   catena della skill `scroll-world` vanno fatte le prove di qualificazione (primo
   fotogramma, arrivo sull'ultimo) descritte lì.
8. **Volo a «isole» sul telefono.** La skill `scroll-world` originale (architettura B) ha
   clip di passaggio che sul telefono restano video, quindi può bloccarsi sugli iPhone come
   SPW95 prima della correzione. Se serve, portare le sequenze di immagini anche ai
   passaggi (`connectorsSeqMobile`).
9. **Instagram, TikTok e risparmio energetico.** Il blocco dei video senza tocco è stato
   osservato nell'app Claude; nelle altre app e con il risparmio energetico è previsto ma
   non provato. Verificare quando si pubblica un link della campagna.
