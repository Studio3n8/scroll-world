# Pipeline: comandi e script

Variabili usate sotto (adattale):

```bash
WORK=/tmp/sw-kf          # cartella di lavoro: keyframe, prompt, sorgenti, fotogrammi
ASSETS=./assets          # cartella letta dalla pagina
mkdir -p "$WORK" "$ASSETS/vid" "$ASSETS/seq"
N=5                      # numero di tratti: keyframe k0 … k$N, tratti t1 … t$N
```

Gli script con array vanno in un file `#!/bin/bash` lanciato con `bash`: in zsh gli array
partono da 1 e i valori slittano.

## 1. Keyframe e storyboard

Stesso preambolo di stile, stesso generatore, stesso formato 16:9 per tutti.

**Codex** (abbonamento ChatGPT; il generatore è `image_gen`). Un keyframe con un vicino
già approvato come riferimento di stile; il prompt va prima di `-i`, e `< /dev/null` serve
quando se ne lanciano più di uno in parallelo:

```bash
gen_kf() { # indice  riferimento.png
  codex exec -C "$WORK" -s workspace-write --skip-git-repo-check \
    'Use the image generation tool ($imagegen) to generate: '"$(cat "$WORK/k$1.txt")"' Wide 16:9 landscape, high resolution. Match the style, light and palette of the reference image exactly. Save it as ./k'"$1"'.png. Do not do anything else.' \
    -i "$2" < /dev/null
}
gen_kf 1 "$WORK/k0.png"     # poi gen_kf 2 "$WORK/k1.png", …
```

Se l'utente ha installata la sua skill per le immagini con Codex, usa quella. Controlla le
dimensioni (`ffprobe` o PIL): tutti i keyframe devono avere la stessa, e il rapporto deve
essere 16:9 (SPW95: 1672×941).

**Foglio da approvare** (adatta `tile` al numero di keyframe; 6 keyframe = 3×2):

```bash
ffmpeg -v error -y -i "$WORK/k%d.png" -vf "scale=640:-2,tile=3x2:padding=8:color=black" \
  -frames:v 1 "$WORK/storyboard.jpg"
```

## 2. Tratti con MiniMax H3

Dati verificati sulla documentazione MiniMax il 14/12/2026:

| Campo | Valore |
|---|---|
| endpoint | `POST https://api.minimax.io/v2/video_generation`, poi `GET /v2/query/video_generation/{task_id}` |
| `model` | `MiniMax-H3` |
| `resolution` | `2K` (0,13 $/s) o `768P` (0,08 $/s); niente 1080p |
| `duration` | intero da 4 a 15 s |
| `generate_audio` | `false` (il default è `true`) |
| `ratio` | non serve: in fl2v segue le immagini |
| immagini | data URI base64 o URL pubblico; lato 256–5760 px, rapporto 0,4–2,5, max 30 MB; corpo max 64 MB; le prime 5 immagini per task sono gratis |
| stati | `queued`, `running`, `succeeded`, `failed`, `cancelled`; video in `task.content.url` |

Non esiste `prompt_optimizer` per H3. I task si possono interrogare per 7 giorni.

`.env` contiene solo il riferimento, per esempio
`MINIMAX_API_KEY=op://<cassaforte>/<elemento>/credential`. Lancio:
`op run --env-file=.env -- python3 gen_leg_h3.py <prompt.txt> <primo.png> <ultimo.png> <secondi> <uscita.mp4> 2K`.
Se si interrompe dopo la riga `task …`, riprendi con lo stesso comando più `--task <id>`:
un nuovo invio paga di nuovo.

```python
#!/usr/bin/env python3
# gen_leg_h3.py  <prompt.txt> <primo.png> <ultimo.png> <secondi> <uscita.mp4> [2K|768P] [--task ID]
# La chiave resta solo nell'header Authorization: mai stamparla né scriverla nei log.
import base64, json, os, sys, time, urllib.error, urllib.request
args = sys.argv[1:]
tid = None
if "--task" in args:
    i = args.index("--task"); tid = args[i + 1]; del args[i:i + 2]
prompt, first, last, secs, out = args[:5]
res = args[5] if len(args) > 5 else "2K"
API = "https://api.minimax.io"
H = {"Authorization": "Bearer " + os.environ["MINIMAX_API_KEY"], "Content-Type": "application/json"}
def uri(p): return "data:image/png;base64," + base64.b64encode(open(p, "rb").read()).decode()
def call(method, path, body=None):
    req = urllib.request.Request(API + path, method=method, headers=H,
                                 data=json.dumps(body).encode() if body else None)
    with urllib.request.urlopen(req, timeout=120) as r: return json.load(r)
if tid is None:
    body = {"model": "MiniMax-H3", "resolution": res, "duration": int(secs), "generate_audio": False,
            "content": [{"type": "text", "text": open(prompt).read()},
                        {"type": "image_url", "image_url": {"url": uri(first)}, "role": "first_frame"},
                        {"type": "image_url", "image_url": {"url": uri(last)}, "role": "last_frame"}]}
    try: resp = call("POST", "/v2/video_generation", body)   # l'unica chiamata a pagamento: mai ripetuta
    except urllib.error.HTTPError as e: sys.exit(f"HTTP {e.code}: {e.read()[:400]!r}")
    tid = resp.get("task_id")
    if not tid: sys.exit("nessun task_id: " + json.dumps(resp)[:400])   # contiene il codice d'errore
print("task", tid, "(riprendi con --task", tid + ")", flush=True)
while True:
    try: t = call("GET", f"/v2/query/video_generation/{tid}")["task"]
    except (urllib.error.URLError, TimeoutError, KeyError, ValueError) as e:
        print("errore di lettura, riprovo:", type(e).__name__, flush=True); time.sleep(20); continue
    if t["status"] in ("succeeded", "failed", "cancelled"): break
    time.sleep(10)
if t["status"] != "succeeded": sys.exit(f"{tid} {t['status']}: {json.dumps(t)[:400]}")
urllib.request.urlretrieve(t["content"]["url"], out)
print("ok", out, "secondi fatturati:", t.get("usage", {}).get("output_seconds"))
```

Un tratto alla volta, avvisando l'utente se `op run` chiede Touch ID:

```bash
op run --env-file=.env -- python3 gen_leg_h3.py "$WORK/t1.txt" "$WORK/k0.png" "$WORK/k1.png" 6 "$WORK/t1.mp4" 2K
```

**Con Seedance 2.0** si usano le funzioni Monid della skill `scroll-world`
(`references/pipeline.md` §7, `gen_conn_monid`): primo fotogramma = K(i−1), ultimo = K(i),
`ratio` esplicito.

## 3. Controllo delle giunture

Ultimo fotogramma del tratto *i* contro il primo del tratto *i+1*, con lo scarto medio
assoluto in percentuale:

```bash
#!/bin/bash
for i in $(seq 1 $((N-1))); do j=$((i+1))
  ffmpeg -v error -y -sseof -0.15 -i "$WORK/t$i.mp4" -update 1 "$WORK/t${i}_ultimo.png"
  ffmpeg -v error -y -i "$WORK/t$j.mp4" -frames:v 1 "$WORK/t${j}_primo.png"
  python3 - "$WORK/t${i}_ultimo.png" "$WORK/t${j}_primo.png" <<'PY'
import sys
from PIL import Image, ImageChops, ImageStat
a, b = (Image.open(p).convert("RGB") for p in sys.argv[1:3])
b = b.resize(a.size)
d = ImageStat.Stat(ImageChops.difference(a, b)).mean
print(f"{sys.argv[1]} → {sys.argv[2]}: scarto medio {sum(d)/3/2.55:.1f}%")
PY
done
```

SPW95: 0,8–1,2 % su quattro giunture, invisibile con `crossfade: 0.04`. Prima guarda la
composizione, poi il numero; sopra il 3 % mostra la coppia all'utente.

## 4. Codifica desktop

```bash
enc() { ffmpeg -v error -y -i "$1" -an -vf "scale='min(1920,iw)':-2,unsharp=5:5:0.8:5:5:0.0" \
  -c:v libx264 -preset slow -crf 20 -pix_fmt yuv420p \
  -g 8 -keyint_min 8 -sc_threshold 0 -movflags +faststart "$2"; echo "enc $2 $(du -h "$2"|cut -f1)"; }
for i in $(seq 1 $N); do
  enc "$WORK/t$i.mp4" "$ASSETS/vid/t$i.mp4"
  ffmpeg -v error -y -i "$ASSETS/vid/t$i.mp4" -frames:v 1 -c:v libwebp -quality 80 "$ASSETS/t$i.webp"
done
```

## 5. Telefono

### 5a. Sorgente verticale

**Catena 9:16** (consigliata): keyframe verticali e tratti 9:16 generati come sopra, poi
`scale=720:1280`, `-g 4`, crf 23.

**Ritaglio panoramico** (solo con l'ok dell'utente): una striscia 9:16 che si sposta
dentro il 16:9 seguendo il soggetto. `A` e `B` sono la posizione di partenza e di arrivo di
ogni tratto, come frazione dello spazio libero (0 = tutto a sinistra, 1 = tutto a destra).
Regola: `B[i] == A[i+1]`, così a ogni giuntura il ritaglio è nello stesso punto. Valori di
SPW95 (l'elemento 0 è un segnaposto):

```bash
#!/bin/bash
A=(0 0.94 0.50 0.50 0.55 0.60); B=(0 0.50 0.50 0.55 0.60 0.91)
for i in 1 2 3 4 5; do
  D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$WORK/t$i.mp4")
  ffmpeg -v error -y -i "$WORK/t$i.mp4" -an \
    -vf "crop=w=ih*9/16:h=ih:x='(iw-ih*9/16)*(${A[$i]}+(${B[$i]}-${A[$i]})*t/$D)':y=0,scale=720:1280:flags=lanczos" \
    -c:v libx264 -preset slow -crf 24 -pix_fmt yuv420p -g 4 -keyint_min 4 -sc_threshold 0 \
    -movflags +faststart "$ASSETS/vid/t$i-m.mp4"
  ffmpeg -v error -y -i "$ASSETS/vid/t$i-m.mp4" -frames:v 1 -c:v libwebp -quality 78 "$ASSETS/t$i-m.webp"
done
```

Prima di codificare, controlla a occhio un fotogramma all'inizio, a metà e alla fine di
ogni tratto: il soggetto deve stare nella striscia.

### 5b. Fogli di fotogrammi

Tutti i fotogrammi di ogni `-m.mp4`, 540×960, 10 per foglio (5 colonne × 2 righe). Il
foglio `s<k>.webp` contiene i fotogrammi da `k*10` a `k*10+9`; l'ultimo può essere
incompleto.

```bash
for i in $(seq 1 $N); do
  mkdir -p "$ASSETS/seq/t$i"
  ffmpeg -v error -y -i "$ASSETS/vid/t$i-m.mp4" \
    -vf "scale=540:960:flags=lanczos,tile=5x2" -c:v libwebp -quality 72 \
    -start_number 0 "$ASSETS/seq/t$i/s%d.webp"
  n=$(ffprobe -v error -count_frames -select_streams v:0 \
      -show_entries stream=nb_read_frames -of csv=p=0 "$ASSETS/vid/t$i-m.mp4")
  echo "t$i: count=$n fogli=$(ls "$ASSETS/seq/t$i" | wc -l)"
done
```

Il `count` stampato va in `seqMobile`. SPW95: 24 fps, 158 fotogrammi per 6 s richiesti
(192 per 8 s), 16–20 fogli per tratto, da 45 a 380 KB per foglio, 13 MB in tutto per 32 s.
I fotogrammi 540×960 sono un po' più morbidi del video 720×1280 sugli schermi 3×: su
SPW95 è stato accettato.

### 5c. Collegamento

```js
seqMobile: { base: 'assets/seq/t1/', count: 158, per: 10, cols: 5 }
```

accanto a `clip`, `clipMobile`, `still`, `stillMobile` di ogni sezione. La pagina di
partenza ricava da qui l'elenco dei file da precaricare.
