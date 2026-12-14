# Prompt

I prompt per i modelli restano in inglese: è la lingua in cui sono stati provati.

## Preambolo di stile

Una sola frase lunga, identica parola per parola all'inizio di ogni prompt di keyframe: è
quella che tiene insieme il mondo. Contiene materiali, luce, colore d'accento, grana,
formato e i divieti (niente testo, loghi, persone). Esempio di SPW95:

```
Photoreal macro product cinematography, pitch-black studio, wet black basalt rock, brushed titanium aluminium, a single thin glowing magenta (#FF0055) line as the only colour accent, cold low-key rim light, shallow depth of field, fine water droplets, subtle film grain, 16:9. No text, no letters, no logos, no people.
```

## Prompt dei keyframe

`[PREAMBOLO] [cosa si vede in questo keyframe, una o due frasi]`

Regole:
- Descrivi lo **stato** della scena in quel punto del volo, non un movimento.
- Lascia nell'inquadratura **qualcosa che prosegue in avanti** (una linea, un sentiero,
  un'apertura): il tratto successivo ci si aggancia.
- Un filo conduttore visivo che passa da un keyframe all'altro aiuta molto (su SPW95 il
  filamento magenta).
- Usa come riferimento di stile un keyframe già approvato.

Esempi di SPW95 (dopo il preambolo):

| Keyframe | Prompt |
|---|---|
| K1 | Extreme close-up on the curved brushed aluminium side of a can covered in droplets; the printed magenta wave line peels off the metal and becomes a thin glowing filament floating forward into the darkness, camera low and close. |
| K2 | Low grazing macro shot across a landscape of wet black basalt, puddles reflecting faint light; the glowing magenta filament runs ahead along the rock surface like a path receding into the dark. |
| K3 | A single heavy water droplet suspended just above wet basalt, perfectly in focus, a magenta reflection inside it; the glowing filament leads straight to it from the foreground. |
| K4 | A narrow channel of dark still water carved into black basalt, seen from just above the surface; the glowing magenta filament floats along the water and continues forward into darkness. |
| K5 | A sealed brushed titanium can standing on wet basalt, seen from low three-quarter angle, mostly in shadow with only a rim light on its edge; the glowing magenta filament ends by wrapping once around its base. |

## Prompt dei tratti — generico (Seedance o altro modello con primo e ultimo fotogramma)

Le due clausole di continuità vanno parola per parola: fanno sì che ogni tratto parta e
arrivi con lo stesso movimento lento in avanti, così alle giunture la velocità non cambia.

```
The shot begins already drifting slowly forward. [MOVIMENTO] The shot ends by settling into a slow, steady forward drift. One continuous take, no cuts, no camera reversal, no on-screen text.
```

`[MOVIMENTO]` = una frase, un solo movimento principale, che porta dallo stato del primo
keyframe a quello dell'ultimo. Esempi di SPW95:

| Tratto | Movimento |
|---|---|
| T1 (K0→K1) | The camera pushes in toward the can and glides close along its curved side as the magenta wave line begins to glow and lift off the metal. |
| T2 (K1→K2) | The camera follows the glowing filament as it leaves the can and dives down to skim low over the wet basalt. |
| T3 (K2→K3) | The camera tracks low along the filament across the rock, puddles sliding past in the foreground, until a heavy droplet comes into focus ahead. |
| T4 (K3→K4) | The camera passes close beside the suspended droplet, half-orbiting it, then continues forward and descends to the surface of a narrow channel of dark water. |
| T5 (K4→K5) | The camera glides just above the dark water following the filament, until a sealed can rises out of the darkness ahead and the filament wraps around its base. |

Dentro il tratto la camera è libera (scendere, seguire di lato, girare attorno a un
oggetto); alla giuntura no: mai all'indietro.

## Prompt dei tratti — MiniMax H3 (formato FL2VA)

H3 vuole una struttura propria (guida ufficiale ai prompt di H3): una prima riga fissa che
colloca le due immagini nel tempo, una riga vuota, poi tre campi e una sola inquadratura.

```
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot 1) aligns with the [DURATA].00-second mark of the target video.

integrated_multimodal_description: [Shot 1] [coda di stile]. The shot begins already drifting slowly forward. [Percorso: com'è il primo fotogramma → cosa cambia in modo visibile → le differenze che si riducono → l'arrivo sullo stato dell'ultimo fotogramma.] The camera [tipo: pushes in / tracks / pedestals down / arcs] with [small / medium] amplitude at [slow] speed. The shot ends by settling into a slow, steady forward drift. One continuous take, no cuts, no camera reversal, no on-screen text.
overall_soundscape: silent.
non_diegetic_music: N/A
```

Regole:
- `[DURATA]` deve essere uguale al `duration` della richiesta.
- Descrivi il **percorso** tra le due immagini, non di nuovo le immagini: il modello le ha.
- Camera in inglese semplice, con tipo, ampiezza e velocità, un solo movimento
  principale. Per i voli in avanti: Push In, Tracking Shot, Pedestal Down, Arc Shot. Mai
  Pull Out.
- Scrivi «no on-screen text». Le scritte già stampate su un oggetto del keyframe restano.
