# Pipeline: comandi e script

## 0. Variabili

Ogni chiamata della shell ricomincia da zero, quindi le variabili si salvano in un file e
ogni comando o script sotto comincia con `source`:

```bash
mkdir -p /tmp/sw-kf
cat > /tmp/sw-kf/vars.sh <<'EOF'
WORK=/tmp/sw-kf            # keyframe, prompt, sorgenti, fotogrammi
ASSETS=$PWD/assets         # cartella letta dalla pagina (lancia dalla cartella del sito)
N=5                        # tratti: keyframe k0 … k$N, tratti t1 … t$N
EOF
```

In ogni blocco: `source /tmp/sw-kf/vars.sh; : "${WORK:?}" "${ASSETS:?}" "${N:?}"; mkdir -p "$ASSETS/vid" "$ASSETS/seq"`.
Gli script con array vanno in un file `#!/bin/bash` lanciato con `bash`: in zsh gli array
partono da 1 e i valori slittano.

Nomi dei file: `k<i>.txt` = preambolo + descrizione del keyframe, `k<i>.png` = keyframe,
`t<i>.txt` = prompt del tratto, `t<i>.mp4` = tratto. Versione verticale (catena 9:16):
`kv<i>.png`, `tv<i>.txt`, `tv<i>.mp4`.

## 1. Keyframe e storyboard

**K0 da un'immagine esistente**: portala in PNG alla stessa dimensione degli altri
keyframe (qui 1672×941, il formato restituito da Codex per il 16:9 su SPW95):

```bash
ffmpeg -v error -y -i hero-originale.jpg \
  -vf "scale=1672:941:force_original_aspect_ratio=increase,crop=1672:941" "$WORK/k0.png"
```

**K1…KN**: con la procedura Codex dell'utente, se ce l'ha (skill per le immagini con
Codex), passando il prompt `k<i>.txt` e un keyframe approvato come riferimento di stile.
Altrimenti con `codex exec` (prompt prima di `-i`; `< /dev/null` se ne lanci più di uno):

```bash
gen_kf() { # indice  riferimento.png  formato ("Wide 16:9 landscape" | "Tall 9:16 portrait")  prefisso (k | kv)
  codex exec -C "$WORK" -s workspace-write --skip-git-repo-check \
    'Use the image generation tool ($imagegen) to generate: '"$(cat "$WORK/k$1.txt")"' '"$3"', high resolution. Match the style, light and palette of the reference image exactly. Save it as ./'"$4$1"'.png. Do not do anything else.' \
    -i "$2" < /dev/null
}
gen_kf 1 "$WORK/k0.png" "Wide 16:9 landscape" k      # poi 2 con k1 come riferimento, …
```

Controlla che tutti i keyframe abbiano la stessa dimensione (`ffprobe` o PIL); se uno è
diverso, portalo alla stessa con il comando di K0.

**Foglio da approvare** (`tile` = colonne×righe per il numero di keyframe; 6 = 3×2):

```bash
ffmpeg -v error -y -i "$WORK/k%d.png" -vf "scale=640:-2,tile=3x2:padding=8:color=black" \
  -frames:v 1 "$WORK/storyboard.jpg"
```

Catena 9:16: stessi prompt con `"Tall 9:16 portrait"` e prefisso `kv` (K0 verticale con
`scale=941:1672…crop=941:1672`), e un secondo foglio da approvare.

## 2. Tratti

### 2a. MiniMax H3

Dati dalla documentazione MiniMax (guida, riferimento API e prezzi, letti il 14/12/2026):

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

`.env` contiene solo il riferimento, per esempio
`MINIMAX_API_KEY=op://<cassaforte>/<elemento>/credential`.

Regola sul pagamento: l'invio (POST) è l'unica chiamata che costa e non si ripete mai.
Lo script stampa subito il `task_id`; se poi si interrompe, si riprende con `--task <id>`.
Se l'invio stesso finisce con un errore di rete, l'esito è incerto: **non rilanciare**,
controlla i task nella console MiniMax.

```python
#!/usr/bin/env python3
# gen_leg_h3.py  <prompt.txt> <primo.png> <ultimo.png> <secondi> <uscita.mp4> [2K|768P] [--task ID]
# La chiave resta solo nell'header Authorization: mai stamparla né scriverla nei log.
import base64, http.client, json, mimetypes, os, sys, time, urllib.error, urllib.request
args = sys.argv[1:]
tid = None
if "--task" in args:
    i = args.index("--task"); tid = args[i + 1]; del args[i:i + 2]
prompt, first, last, secs, out = args[:5]
res = args[5] if len(args) > 5 else "2K"
API = "https://api.minimax.io"
H = {"Authorization": "Bearer " + os.environ["MINIMAX_API_KEY"], "Content-Type": "application/json"}
def uri(p):
    mt = mimetypes.guess_type(p)[0] or "image/png"
    return f"data:{mt};base64," + base64.b64encode(open(p, "rb").read()).decode()
def call(method, path, body=None):
    req = urllib.request.Request(API + path, method=method, headers=H,
                                 data=json.dumps(body).encode() if body else None)
    with urllib.request.urlopen(req, timeout=120) as r: return json.load(r)
if tid is None:
    body = {"model": "MiniMax-H3", "resolution": res, "duration": int(secs), "generate_audio": False,
            "content": [{"type": "text", "text": open(prompt).read()},
                        {"type": "image_url", "image_url": {"url": uri(first)}, "role": "first_frame"},
                        {"type": "image_url", "image_url": {"url": uri(last)}, "role": "last_frame"}]}
    try: resp = call("POST", "/v2/video_generation", body)
    except urllib.error.HTTPError as e: sys.exit(f"rifiutato, HTTP {e.code}: {e.read()[:400]!r}")
    except (OSError, http.client.HTTPException) as e:
        sys.exit(f"invio dall'esito incerto ({type(e).__name__}): NON rilanciare, controlla i task nella console MiniMax")
    tid = resp.get("task_id")
    if not tid: sys.exit("nessun task_id: " + json.dumps(resp)[:400])   # contiene il codice d'errore
print("task", tid, "(riprendi con --task", tid + ")", flush=True)
fails = 0
while True:
    try:
        r = call("GET", f"/v2/query/video_generation/{tid}"); t = r["task"]; fails = 0
    except urllib.error.HTTPError as e:
        if e.code != 429 and 400 <= e.code < 500: sys.exit(f"HTTP {e.code}: {e.read()[:400]!r}")
        fails += 1; err = f"HTTP {e.code}"
    except KeyError:
        sys.exit("risposta senza task: " + json.dumps(r)[:400])
    except (OSError, http.client.HTTPException, ValueError) as e:
        fails += 1; err = type(e).__name__
    else:
        if t["status"] in ("succeeded", "failed", "cancelled"): break
        time.sleep(10); continue
    if fails >= 15: sys.exit(f"{tid}: troppi errori di lettura ({err}); riprendi più tardi con --task {tid}")
    print("errore di lettura, riprovo:", err, flush=True); time.sleep(20)
if t["status"] != "succeeded": sys.exit(f"{tid} {t['status']}: {json.dumps(t)[:400]}")
urllib.request.urlretrieve(t["content"]["url"], out)
print("ok", out, "secondi fatturati:", t.get("usage", {}).get("output_seconds"))
```

Salva lo script come `$WORK/gen_leg_h3.py`. Un tratto alla volta, avvisando l'utente se
`op run` chiede Touch ID:

```bash
source /tmp/sw-kf/vars.sh
op run --env-file=.env -- python3 "$WORK/gen_leg_h3.py" "$WORK/t1.txt" "$WORK/k0.png" "$WORK/k1.png" 6 "$WORK/t1.mp4" 2K
```

Catena 9:16: `tv<i>.txt`, `kv<i-1>.png`, `kv<i>.png` → `tv<i>.mp4`.

### 2b. Seedance 2.0 via Monid

Usa le funzioni `monid_frame_url`, `monid_wait` e `gen_conn_monid` della skill originale
(`skills/scroll-world/references/pipeline.md` §7): incollale nello stesso script, poi
questo adattatore. `gen_conn_monid` legge `conn_<i>.txt`, scrive `conn_<i>.mp4` e ha
`ratio:"16:9"` scritto dentro: per la catena 9:16 cambia quel valore in `"9:16"`.

```bash
VRES=1080p                       # 1080p | 720p | 480p
gen_leg_monid() { # indice secondi
  cp "$WORK/t$1.txt" "$WORK/conn_$1.txt"
  CONN_DUR=$2 gen_conn_monid "$1" "$WORK/k$(($1-1)).png" "$WORK/k$1.png" \
    && mv "$WORK/conn_$1.mp4" "$WORK/t$1.mp4"
}
gen_leg_monid 1 6
```

## 3. Controllo delle giunture

Ultimo fotogramma del tratto *i* contro il primo del tratto *i+1*, con lo scarto medio
assoluto in percentuale:

```bash
#!/bin/bash
source /tmp/sw-kf/vars.sh; : "${WORK:?}" "${N:?}"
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
source /tmp/sw-kf/vars.sh; : "${WORK:?}" "${ASSETS:?}" "${N:?}"; mkdir -p "$ASSETS/vid"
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

**Catena 9:16** (consigliata): codifica i tratti verticali e il loro poster.

```bash
source /tmp/sw-kf/vars.sh
for i in $(seq 1 $N); do
  ffmpeg -v error -y -i "$WORK/tv$i.mp4" -an -vf "scale=720:1280:flags=lanczos" \
    -c:v libx264 -preset slow -crf 23 -pix_fmt yuv420p -g 4 -keyint_min 4 -sc_threshold 0 \
    -movflags +faststart "$ASSETS/vid/t$i-m.mp4"
  ffmpeg -v error -y -i "$ASSETS/vid/t$i-m.mp4" -frames:v 1 -c:v libwebp -quality 78 "$ASSETS/t$i-m.webp"
done
```

Il controllo delle giunture (§3) va fatto anche sui `tv*`.

**Ritaglio panoramico** (solo con l'ok dell'utente): una striscia 9:16 che si sposta
dentro il 16:9 seguendo il soggetto. `A` e `B` sono la posizione di partenza e di arrivo di
ogni tratto, come frazione dello spazio libero (0 = tutto a sinistra, 1 = tutto a destra).
Regola: `B[i] == A[i+1]`, così a ogni giuntura il ritaglio è nello stesso punto. Valori di
SPW95 (l'elemento 0 è un segnaposto):

```bash
#!/bin/bash
source /tmp/sw-kf/vars.sh; : "${WORK:?}" "${ASSETS:?}"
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

Prima di codificare, guarda un fotogramma all'inizio, a metà e alla fine di ogni tratto:
il soggetto deve stare nella striscia.

### 5b. Fogli di fotogrammi

Tutti i fotogrammi di ogni `-m.mp4`, 540×960, 10 per foglio (5 colonne × 2 righe). Il
foglio `s<k>.webp` contiene i fotogrammi da `k*10` a `k*10+9`; l'ultimo può essere
incompleto.

```bash
source /tmp/sw-kf/vars.sh; : "${ASSETS:?}" "${N:?}"
for i in $(seq 1 $N); do
  mkdir -p "$ASSETS/seq/t$i"; rm -f "$ASSETS/seq/t$i"/s*.webp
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
