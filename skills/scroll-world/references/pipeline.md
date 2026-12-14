# Pipeline: copy-paste scripts (bash 3.2 safe)

Set these once. `NAMES` is the ordered section ids; the last is the hero/finale.

```bash
WORK=/tmp/scroll-world           # scratch dir for prompts, sources, frames
ASSETS=./assets                  # where the site reads stills (webp) + clips (mp4)
mkdir -p "$WORK" "$ASSETS/vid"
NAMES="farm kitchen shop delivery plaza finale"   # <-- your section ids, in order

# Chain video model — ONE for every chained clip (SKILL Step 4 roster).
# Must accept --start-image AND --end-image (verify: higgsfield model get <model>):
# seedance_2_0 | kling3_0 | seedance_2_0_mini (draft tier). Reference-only models can't
# hold a seam; models without --mode (e.g. kling3_0_turbo) need their own flag branch below.
# DEFAULT backend: Monid pay-per-clip (§7 — gen_dive_monid/gen_conn_monid with
# VRES=1080p|720p|480p instead of VOPTS). The gen_dive/gen_conn functions in §2/§4
# below are the Higgsfield-credits FALLBACK (and the only home of kling3_0/mini).
# Fixed-keyframe variant + MiniMax H3 (direct API, fl2v): §8 — H3 does NOT go through
# $VMODEL; it has its own script there. Phone frame sequences: §9.
VMODEL=seedance_2_0
case "$VMODEL" in                                  # per-model flags + durations (bash 3.2 safe)
  kling3_0)          VOPTS="--mode std --sound off";          DIVE_DUR=10; CONN_DUR=5 ;;  # no --resolution param on Kling
  seedance_2_0_mini) VOPTS="--mode std --resolution 720p";    DIVE_DUR=8;  CONN_DUR=5 ;;  # cheap frame-locked previz
  *)                 VOPTS="--mode std --resolution 1080p";   DIVE_DUR=8;  CONN_DUR=5 ;;  # seedance_2_0 default
esac
```

Higgsfield generations take minutes — every `higgsfield ... --wait` call below is meant
to run inside a **backgrounded** script. Launch the whole script with your tool's
background/detached mode and poll the progress log; never block the foreground.

## 1. Scene stills (Step 2)

Write one prompt file per section to `$WORK/still_<name>.txt` (see prompts.md), then:

```bash
gen_still() { # name
  higgsfield generate create gpt_image_2 --prompt "$(cat "$WORK/still_$1.txt")" \
    --aspect_ratio 3:2 --resolution 2k --quality high --wait --wait-timeout 15m --json \
    > "$WORK/still_$1.json" 2> "$WORK/still_$1.err"
  url=$(jq -r '.[0].result_url // empty' "$WORK/still_$1.json")
  [ -n "$url" ] && curl -fsSL "$url" -o "$WORK/still_$1.png" && echo "still $1 ok" || echo "still $1 FAIL"
}
for n in $NAMES; do gen_still "$n" & done ; wait
```

Codex variant (STILLS_SOURCE=codex, SKILL Step 1.7 — subscription-billed, zero
credits; ~1–3 min each, parallelize in small batches):

```bash
gen_still_codex() { # name   (< /dev/null is REQUIRED for parallel calls — see SKILL Gotchas)
  codex exec -C "$WORK" -s workspace-write --skip-git-repo-check \
    'Use the image generation tool ($imagegen) to generate: '"$(cat "$WORK/still_$1.txt")"' Wide 3:2 landscape, high resolution. Save it as ./still_'"$1"'.png. Do not do anything else.' \
    > "$WORK/still_$1.codex.log" 2>&1 < /dev/null
  [ -f "$WORK/still_$1.png" ] && echo "still $1 ok (codex)" || echo "still $1 FAIL (see .codex.log)"
}
```

Convert to webp for the site (and optionally run knockout.py first for transparency):

```bash
for n in $NAMES; do cwebp -quiet -q 84 -resize 1800 0 "$WORK/still_$n.png" -o "$ASSETS/$n.webp"; done
```

Review the stills for cohesion before continuing. Re-roll any off-style one (optionally
add `--image "$WORK/still_<good>.png"` to lock style).

## 2. Dive-in clips (Step 4)

Prompt files at `$WORK/dive_<name>.txt`. Start image = the solid-bg still PNG.

```bash
gen_dive() { # name                       ($VOPTS is unquoted on purpose — word-split flags)
  higgsfield generate create "$VMODEL" --prompt "$(cat "$WORK/dive_$1.txt")" \
    --start-image "$WORK/still_$1.png" \
    $VOPTS --aspect_ratio 16:9 --duration "$DIVE_DUR" \
    --wait --wait-timeout 20m --json > "$WORK/dive_$1.json" 2> "$WORK/dive_$1.err"
  url=$(jq -r '.[0].result_url // empty' "$WORK/dive_$1.json")
  [ -n "$url" ] && curl -fsSL "$url" -o "$WORK/dive_$1.mp4" && echo "dive $1 ok" || echo "dive $1 FAIL"
}
for n in $NAMES; do gen_dive "$n" & done ; wait
```

Re-roll individual failures (503 / credit race are transient):
`gen_dive shop`  (just that one).

## 3. Extract boundary frames — the seam handoff (Step 5)

For each adjacent pair, the connector's start = dive_i's LAST frame, end = dive_{i+1}'s
FIRST frame — extracted from the **rendered videos**, never the stills.

```bash
set -- $NAMES
prev=""
for n in "$@"; do
  ffmpeg -v error -ss 0 -i "$WORK/dive_$n.mp4" -frames:v 1 -q:v 2 "$WORK/first_$n.png"      # establishing
  ffmpeg -v error -sseof -0.15 -i "$WORK/dive_$n.mp4" -frames:v 1 -q:v 2 "$WORK/last_$n.png" # interior
done
```

## 4. Connector clips (Step 5)

Prompt files at `$WORK/conn_<i>.txt` (i = 1..N-1). Iterate adjacent pairs:

```bash
gen_conn() { # i startPng endPng          (end-image required → seedance/kling3_0 only)
  higgsfield generate create "$VMODEL" --prompt "$(cat "$WORK/conn_$1.txt")" \
    --start-image "$2" --end-image "$3" \
    $VOPTS --aspect_ratio 16:9 --duration "$CONN_DUR" \
    --wait --wait-timeout 20m --json > "$WORK/conn_$1.json" 2> "$WORK/conn_$1.err"
  url=$(jq -r '.[0].result_url // empty' "$WORK/conn_$1.json")
  [ -n "$url" ] && curl -fsSL "$url" -o "$WORK/conn_$1.mp4" && echo "conn $1 ok" || echo "conn $1 FAIL"
}
set -- $NAMES ; i=0 ; prev=""
for n in "$@"; do
  if [ -n "$prev" ]; then i=$((i+1)); gen_conn "$i" "$WORK/last_$prev.png" "$WORK/first_$n.png" & fi
  prev="$n"
done ; wait
```

## 5. Encode everything for scrubbing (Step 6)

Native resolution (1080p from seedance std; kling3_0 std returned **720p** in testing —
never upscale, encode what ffprobe reports), crf 20, GOP 8, light sharpen, no audio,
faststart. Same for dives + connectors.

```bash
enc() { ffmpeg -v error -y -i "$1" -an -vf "unsharp=5:5:0.8:5:5:0.0" \
  -c:v libx264 -preset slow -crf 20 -pix_fmt yuv420p \
  -g 8 -keyint_min 8 -sc_threshold 0 -movflags +faststart "$2"; echo "enc $2 $(du -h "$2"|cut -f1)"; }

for n in $NAMES; do enc "$WORK/dive_$n.mp4" "$ASSETS/vid/$n.mp4"; done
i=0; for f in "$WORK"/conn_*.mp4; do i=$((i+1)); enc "$f" "$ASSETS/vid/conn$i.mp4"; done
```

Now the engine config's `sections[k].clip = assets/vid/<name>.mp4` and
`connectors = [assets/vid/conn1.mp4, …]` (length N-1, in order).

## 6. Centre-crop mobile encodes — FALLBACK ONLY, not the mobile version

**The mobile version is the native 9:16 portrait chain (§6b).** This section's crop
encodes exist for one case: the user opted into mobile but credits can't cover the
portrait chain — and shipping them must be called out and approved, never silent
(portrait phones will see the landscape film's centre ~26%). The encode mechanics
matter either way: scrubbing sets `currentTime` every frame, and a phone decoder's
**seek cost scales with how many frames it must decode from the nearest keyframe** — so
a 1080p `-g 8` master that scrubs fine on a laptop stutters on a phone. A **smaller
frame + tighter GOP** fixes that (and halves the bytes on cellular). The crop `-m.mp4`
sibling per clip:

```bash
# 720p, GOP 4 (twice the keyframes = ~half the seek-decode work), crf 23, same sharpen/faststart.
encm() { ffmpeg -v error -y -i "$1" -an -vf "scale=-2:720,unsharp=5:5:0.6:5:5:0.0" \
  -c:v libx264 -preset slow -crf 23 -pix_fmt yuv420p \
  -g 4 -keyint_min 4 -sc_threshold 0 -movflags +faststart "$2"; echo "encm $2 $(du -h "$2"|cut -f1)"; }

for n in $NAMES; do encm "$WORK/dive_$n.mp4" "$ASSETS/vid/$n-m.mp4"; done
i=0; for f in "$WORK"/conn_*.mp4; do i=$((i+1)); encm "$f" "$ASSETS/vid/conn$i-m.mp4"; done
```

Wire the variants in the engine config — the engine serves them automatically on phones,
falling back to the desktop `clip` when a mobile one is absent:

```js
sections[k].clipMobile = 'assets/vid/<name>-m.mp4';
connectorsMobile = ['assets/vid/conn1-m.mp4', …];   // length N-1, in order
```

If phone scrubbing still stutters, tighten the GOP further (`-g 2`, or `-g 1` for all-intra
= instant seeks at the cost of larger files); if cellular weight is the bigger worry, raise
`crf` (24–26) or drop to `scale=-2:600`. If the master is already 720p (e.g. kling3_0 std),
the mobile encode still pays off — the tighter GOP is what makes phone seeks cheap. All-mobile encodes stay 16:9 — the engine
centre-crops them; see the portrait note in SKILL Step 8 / prompts.md.

## 6b. Native 9:16 portrait chain — THE mobile version (Step 1.6 opt-in)

When the user opts into mobile, this is what they get: a **parallel 9:16 chain** rendered
natively for phones and shipped as the mobile variants — never the §6 crops (those are the
no-credits stopgap). Same seam laws as the main chain — the portrait chain frame-locks
against its own rendered frames, never the landscape ones. Budget ~2N-1 video gens +
re-rolls (interiors trip the NSFW filter in portrait too); state the credit cost at the
Step 1.6 interview.

1. **Portrait start canvases.** Don't hand the video model a 3:2 still and hope: composite
   each scene onto a 1080×1920 canvas in the page bg colour (island at ~94% width, visual
   centre at ~45% height). The render then opens exactly on what the portrait poster shows.
   For knocked-out stills, composite the RGBA over the bg colour first.
2. **Dives/legs**: same prompt templates with a portrait clause up front ("Vertical
   portrait composition, the diorama centered with generous [bg] space above and below"),
   `--aspect_ratio 9:16`, same model/params as the main chain. Review each last frame
   before chaining, as ever.
3. **Connectors**: extract first/last frames **from the 9:16 renders** and generate 9:16
   connectors between them. A native 9:16 scene mixed into cropped-16:9 neighbours pops at
   both seams — the portrait chain must be complete, not partial.
4. **Encode** with the §6 settings but portrait-oriented scale: `scale=720:-2` (720 wide),
   `-g 4`, crf 23 → these ARE the `-m.mp4` mobile files (and they replace any §6 crop
   stopgaps that shipped earlier).
5. **Posters**: extract each 9:16 dive's first frame → webp → wire as the section's
   `stillMobile` so the poster matches the portrait video's frame 0 (no landscape→portrait
   flash when the clip paints). Engine support: `sections[k].stillMobile`.

## 7. Monid backend — Seedance 2.0 pay-per-clip (the DEFAULT; qualified 2026-07-25)

`bytedance /v1/video/seedance-2.0` via Monid is the roster's `seedance_2_0` billed
per clip in USD, and the **default** chain backend (SKILL Step 4 → Monid backend;
both probes passed) — use these functions in the §2/§4 loops unless the build fell
back to Higgsfield credits. Same chain laws as everywhere else — only the I/O
differs: **frames ride Monid's free `sfs` file
system** (inline base64 is rejected), **`ratio` must be explicit** (the adaptive
default follows the input image's aspect), and runs are fire-and-poll. Token-priced
`w×h×24×sec/1024` at $7/1M (480p/720p), $7.7/1M (1080p) — measured: 1080p ≈ $2.99
dive / $1.87 connector; 720p ≈ $1.21 / $0.76; 480p previz ≈ $0.28 / $0.35.

```bash
# helper: upload a local frame to sfs, print a signed public URL for it ($0).
# NB: /cat and /ls take the SAME relative path you gave /put — not the
# "home/..."-prefixed path /put echoes back (that one 404s).
monid_frame_url() { # localPng remoteName  (JPEG-compresses on the way up)
  jpg="$WORK/sfs_$2.jpg"
  ffmpeg -v error -y -i "$1" -vf "scale='min(1536,iw)':-2" -q:v 2 "$jpg"
  size=$(stat -f%z "$jpg")
  up=$(NO_COLOR=1 monid run -p sfs -e /put \
    -i "{\"path\":\"chain/$2.jpg\",\"sizeBytes\":$size,\"ttl\":\"1h\"}" -w 60 -j \
    | jq -r '.output.uploadUrl')
  curl -fsS -T "$jpg" "$up" > /dev/null
  NO_COLOR=1 monid run -p sfs -e /cat -i "{\"path\":\"chain/$2.jpg\",\"ttl\":\"1d\"}" \
    -w 60 -j | jq -r '.output.url'
}

# fire-and-poll (the CLI's -w caps at 120s and seedance can exceed it)
monid_wait() { # runId outJson
  while :; do
    NO_COLOR=1 monid runs get -r "$1" -j > "$2" 2>/dev/null
    case "$(jq -r '.status // empty' "$2")" in
      COMPLETED|FAILED|BLOCKED|STOPPED|TIME_OUT) break ;;
    esac
    sleep 8
  done
}

gen_dive_monid() { # name   (VRES=1080p|720p|480p; DIVE_DUR as usual)
  furl=$(monid_frame_url "$WORK/still_$1.png" "still_$1")
  jq -n --arg p "$(cat "$WORK/dive_$1.txt")" --arg u "$furl" --arg r "$VRES" \
    '{content:[{type:"text",text:$p},
               {type:"image_url",image_url:{url:$u},role:"first_frame"}],
      resolution:$r, duration:'"$DIVE_DUR"', ratio:"16:9", generate_audio:false}' \
    > "$WORK/dive_$1.body.json"
  rid=$(NO_COLOR=1 monid run -p bytedance -e /v1/video/seedance-2.0 \
    -f "$WORK/dive_$1.body.json" -j | jq -r '.runId')
  monid_wait "$rid" "$WORK/dive_$1.json"
  url=$(jq -r '.output.content.video_url // empty' "$WORK/dive_$1.json")
  [ -n "$url" ] && curl -fsSL "$url" -o "$WORK/dive_$1.mp4" \
    && echo "dive $1 ok (\$$(jq -r '.cost.value' "$WORK/dive_$1.json"))" \
    || echo "dive $1 FAIL ($(jq -r '.status' "$WORK/dive_$1.json"))"
}

gen_conn_monid() { # i startPng endPng
  su=$(monid_frame_url "$2" "conn$1_start"); eu=$(monid_frame_url "$3" "conn$1_end")
  jq -n --arg p "$(cat "$WORK/conn_$1.txt")" --arg s "$su" --arg e "$eu" --arg r "$VRES" \
    '{content:[{type:"text",text:$p},
               {type:"image_url",image_url:{url:$s},role:"first_frame"},
               {type:"image_url",image_url:{url:$e},role:"last_frame"}],
      resolution:$r, duration:'"$CONN_DUR"', ratio:"16:9", generate_audio:false}' \
    > "$WORK/conn_$1.body.json"
  rid=$(NO_COLOR=1 monid run -p bytedance -e /v1/video/seedance-2.0 \
    -f "$WORK/conn_$1.body.json" -j | jq -r '.runId')
  monid_wait "$rid" "$WORK/conn_$1.json"
  url=$(jq -r '.output.content.video_url // empty' "$WORK/conn_$1.json")
  [ -n "$url" ] && curl -fsSL "$url" -o "$WORK/conn_$1.mp4" \
    && echo "conn $1 ok (\$$(jq -r '.cost.value' "$WORK/conn_$1.json"))" \
    || echo "conn $1 FAIL ($(jq -r '.status' "$WORK/conn_$1.json"))"
}
```

Default usage in §2/§4: same loops, `gen_dive_monid`/`gen_conn_monid` in place of
the Higgsfield `gen_dive`/`gen_conn` (mobile chain: `ratio:"9:16"` and the §6b
portrait canvases). Previz: same functions with `VRES=480p`.
Result URLs expire (~24–48 h) — the functions download immediately. Read the billed
`cost.value` per clip (echoed in the ok-line) and `monid balance` between phases; a
`BLOCKED` status is a workspace budget/run cap — terminal, surface it to the user.
Frame extraction, encoding, QA: identical to the Higgsfield path.

**Qualification harness for future/changed endpoints** (each probe = one cheap 480p
clip): (1) prompt + first_frame from a real still → downloaded video's frame 0 must
match the still (eyeball + PSNR ≳ 30 dB) and `cost.value` must match the advertised
cell; (2) add a last_frame from a *different* still → the final frame must land on
that composition (Seedance-style near-miss ok — the crossfade covers it). Known
failure to watch for (it's why the harness exists): `minimax /v1/video_generation`
still silently drops the image when `prompt` is present — image-only output proves
nothing about steerability.

## 8. Fixed-keyframe legs + MiniMax H3 (variant; SKILL Step 4 → Fixed keyframes)

The alternative to the chain, used for SPW95 «Il tracciato» (2026-12-14). Keyframes
`k0.png … kN.png` are generated and **approved before any video spend**; then each leg
`t<i>` is one independent first+last-frame (fl2v) render `k<i-1> → k<i>`. No chain, no
drafts: every leg is a final, so nothing is paid twice. Legs don't wait on each other,
but run them **one at a time** when the key comes from 1Password (Touch ID prompts, below).

**Keyframes.** Same still source and byte-identical style preamble for all of them
(Codex `image_gen` or Higgsfield, Step 2), 16:9 at one fixed size (SPW95: 1672×941 from
Codex). Generate K1 with K0 as style reference, then each Kn with an approved neighbour.
Put all N+1 side by side in one contact sheet and get the user's OK on it — this sheet
*is* the storyboard and the last free moment to change a scene.

```bash
# contact sheet for approval: k0..k5 in a 3x2 grid (adjust tile= to your keyframe count)
ffmpeg -v error -y -i "$WORK/k%d.png" -vf "scale=640:-2,tile=3x2:padding=8:color=black" \
  -frames:v 1 "$WORK/keyframes-sheet.jpg"
```

**MiniMax H3 call** (API v2, fl2v). Facts verified 2026-12-14 on platform.minimax.io:
`model: MiniMax-H3`; `resolution` `2K` ($0.13/s) or `768P` ($0.08/s) — **no 1080p**; 480P
exists only on `MiniMax-H3-Highspeed` ($0.04/s) and `-Lite` ($0.025/s), different models,
so don't use them for previz of a 2K H3 build; `duration` integer 4–15 s;
`generate_audio` defaults to **true** → pass `false`; `ratio` is ignored in fl2v (adaptive,
follows the images — hand it 16:9 keyframes); first 5 input images per task are free.
Images go inline as `data:image/png;base64,…` (side 256–5760 px, ratio 0.4–2.5, ≤30 MB
each, body ≤64 MB) — unlike Monid, inline is fine. No `prompt_optimizer` on H3.
A returned `task_id` does **not** mean the images were accepted: follow the task to a
terminal state. Tasks stay queryable for 7 days; download the result immediately.

Reconstructed from the SPW95 notes (the build ran an equivalent script on the user's
Mac; endpoint, body shape, `task.content.url` and status names are from MiniMax's v2 docs
as read on 2026-12-14). POST once, then poll with retries; if the script dies after the
POST, resume with `--task <id>` instead of re-running — a re-run pays again.

```python
#!/usr/bin/env python3
# gen_leg_h3.py  <prompt.txt> <first.png> <last.png> <seconds> <out.mp4> [2K|768P] [--task ID]
# Run as:  op run --env-file=.env -- python3 gen_leg_h3.py …
# .env holds ONLY the reference, e.g.  MINIMAX_API_KEY=op://<vault>/<item>/credential
# Never print, log or echo the key; it lives only in the Authorization header.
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
    resp = call("POST", "/v2/video_generation", body)       # the only billed call — never retried
    tid = resp.get("task_id")
    if not tid: sys.exit("no task_id: " + json.dumps(resp)[:400])   # carries the error code
print("task", tid, "(resume with --task", tid + ")", flush=True)
while True:
    try: t = call("GET", f"/v2/query/video_generation/{tid}")["task"]
    except (urllib.error.URLError, TimeoutError, KeyError, ValueError) as e:
        print("poll error, retrying:", type(e).__name__, flush=True); time.sleep(20); continue
    if t["status"] in ("succeeded", "failed", "cancelled"): break
    time.sleep(10)
if t["status"] != "succeeded": sys.exit(f"{tid} {t['status']}: {json.dumps(t)[:400]}")
urllib.request.urlretrieve(t["content"]["url"], out)
print("ok", out, "billed s:", t.get("usage", {}).get("output_seconds"))
```

Error codes worth recognising: 1004/401 wrong key (check the `op://` reference), 1008/402
no API credit (API balance ≠ app credits), 1026/422 sensitive content (reword), 1002/429
rate limit (wait), 2013/400 bad params (read the message), 1000/500 retry.

**Prompt** (H3 FL2VA format, template in prompts.md → Fixed-keyframe leg prompt): fixed
first line mapping Picture 1 → 0.00 s and Picture 2 → `<duration>` s, one `[Shot 1]`, the
two continuity clauses verbatim, one camera move. SPW95 durations: 6 s per leg, 8 s for
the finale leg (32 s, $4.16 at 2K, every leg first try).

**1Password / Touch ID.** `op run` may ask for Touch ID on each launch, and the unlock can
expire between legs: a leg launched while nobody is at the Mac times out (SPW95: T5
timed out twice). Tell the user before each leg, or run the legs back-to-back while they
are at the machine. Nothing is billed until the POST goes through.

**Seam check** (before encoding): leg i's last frame vs leg i+1's first frame. Both were
pinned to the same keyframe by two different renders, so they are close but not identical:

```bash
for i in 1 2 3 4; do j=$((i+1))   # legs-1 seams; adjust to your leg count
  ffmpeg -v error -y -sseof -0.15 -i "$WORK/t$i.mp4" -update 1 "$WORK/t${i}_last.png"
  ffmpeg -v error -y -i "$WORK/t$j.mp4" -frames:v 1 "$WORK/t${j}_first.png"
  python3 - "$WORK/t${i}_last.png" "$WORK/t${j}_first.png" <<'PY'
import sys
from PIL import Image, ImageChops, ImageStat
a, b = (Image.open(p).convert("RGB") for p in sys.argv[1:3])
b = b.resize(a.size)
d = ImageStat.Stat(ImageChops.difference(a, b)).mean
print(f"{sys.argv[1]} → {sys.argv[2]}: mean abs diff {sum(d)/3/2.55:.1f}%")
PY
done
```

On SPW95 this script measures 0.8–1.2 % on the four seams (the build itself reported
2.5–3.9 % with a stricter comparison of the same frames): invisible at scroll speed with
`crossfade: 0.04`. One build's calibration, not a law: re-roll on any composition change
(object moved, framing different), and look hard above ~3 % with this script.

**Encode** with §5 (desktop), adding `scale=1920:-2,` in front of the `unsharp` filter for
2K sources (2560×1440 is too heavy to scrub; SPW95 used crf 22, §5's crf 20 is the rule),
and §9 (phone). Wire as architecture A: one section per leg, `connectors: []`, small
`crossfade` (0.04 was enough for SPW95).

## 9. Phone: frame sequences (the reliable phone path) + panning crop

**Why.** On iOS a page with several scrubbed `<video>` elements is fragile: in the Claude
app's webview `play()` only worked after a *real* tap (touchend/pointerup/click, not
touchstart) — other in-app browsers and Low Power Mode are expected to do the same — and
iOS limits how many videos decode at once: SPW95's first phone build played the first
legs and froze on the last two. Frame sequences on a `<canvas>` (engine `seqMobile`) have neither problem.
Desktop keeps the video clips.

**1. Portrait source.** Best: the native 9:16 chain (§6b, ask at Step 1.6 with its cost).
Stopgap, only with the user's explicit OK on each build (SPW95 accepted it): a **panning
9:16 crop of the 16:9 leg** that follows the subject, start/end x-positions chosen per leg
so each crop's last frame lines up with the next crop's first frame (same x at a seam).
Run it as a `#!/bin/bash` script (`bash crop.sh`): zsh arrays are 1-indexed and would
shift every value.

```bash
#!/bin/bash
# x positions as a fraction of the free width, start (A) and end (B) per leg.
# Seam rule: B[i] == A[i+1], so the crops hand off at the same position.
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

**2. Frame sheets.** Every frame of each `-m.mp4`, 540×960, packed 10 per sheet (5×2),
webp. Sheet `s<k>.webp` holds frames `k*10 … k*10+9`; the last sheet may be partial.

```bash
for i in 1 2 3 4 5; do
  mkdir -p "$ASSETS/seq/t$i"
  ffmpeg -v error -y -i "$ASSETS/vid/t$i-m.mp4" \
    -vf "scale=540:960:flags=lanczos,tile=5x2" -c:v libwebp -quality 72 \
    -start_number 0 "$ASSETS/seq/t$i/s%d.webp"
  n=$(ffprobe -v error -count_frames -select_streams v:0 \
      -show_entries stream=nb_read_frames -of csv=p=0 "$ASSETS/vid/t$i-m.mp4")
  echo "t$i: count=$n sheets=$(ls "$ASSETS/seq/t$i" | wc -l)"
done
```

SPW95 numbers: 24 fps; H3 returned 158 frames (6.6 s) for a 6 s request and 192 for 8 s,
so always take `count` from ffprobe, never from the requested duration. 16–20 sheets per
leg, 45–380 KB per sheet, **13 MB of sheets for 32 s** vs 12 MB of `-m.mp4` — same weight,
no decoder limits. 540×960 frames are softer than the 720×1280 video on 3× screens; SPW95
accepted that.

**3. Wire** each section with `seqMobile: { base: 'assets/seq/t<i>/', count: <n>, per: 10, cols: 5 }`
(the `count` printed above) next to its `clip`, `clipMobile`, `still`, `stillMobile`.

**4. Preload behind a loading screen** (index-template.html): desktop downloads the
clips, phones download the sheets, 3 at a time in flight order, as blobs handed to the
engine through `resolve`; the list is derived from the config. Progress is shown (SPW95:
the magenta line drawing itself plus a percentage); after 9 s an «Enter now» button
appears; on mount the first scene fades up from black. On phones, frame sequences plus
the preload fixed «the last legs freeze»; on desktop the preload only removes mid-scroll
loading. Keep full preload under ~40 MB (SKILL Step 7).

**5. Phone copy.** Headline only, smaller (`clamp(1.35rem, 6.2vw, 1.75rem)`), eyebrow/body/
tags hidden (template CSS) — on a portrait frame the full copy block covers the subject.

## Notes

- `.[0].result_url` is the field on the `--wait --json` job object. `.min_result_url` is
  a lower-res preview if you ever want it.
- **NSFW fallback across models**: if one clip keeps getting flagged on seedance after
  re-rolls + prompt scrubbing, regenerate just that clip on `kling3_0` with the SAME
  start/end frames: `VMODEL=kling3_0; VOPTS="--mode std --sound off"; gen_conn 3 …` —
  then restore your chain model. See SKILL Gotchas for the trade-off.
- **Previz on the cheap**: run the whole chain once with `VMODEL=seedance_2_0_mini`
  (frame-locking intact, ~720p) to validate the journey and seams before spending
  full-model credits — because it's still seamless, the previz translates directly to the
  final render. Don't reach for reference-only models here: without `--start/--end-image`
  they can't hold a seam, so their output can't be chained (Step 4 rule).
- If a whole batch stalls, check `higgsfield workspace list` for credits and
  `$WORK/*.err` for the reason.
- Concurrency: launching ~5–6 gens at once is fine; much more can trigger transient
  credit/race errors — stagger or re-roll.
