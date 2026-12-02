# AGENTS.md

Guidance for AI agents (Claude Code and others) working in this repo. This project is a
collaboration: agents are expected to offer opinions, push back and suggest improvements,
not just execute. Record that input in the log at the bottom.

## Project

A Reolink camera watches a safflower tray feeder. On motion, the service grabs a burst of
frames, finds the bird (YOLO), guesses the species (a small classifier on BioCLIP 2
features), and posts to Discord with the top guesses as buttons. Adam's answer is the
ground truth that the classifier retrains on. **An unanswered post is never a
confirmation and never trains anything.**

The rebuild plan, its decisions and phase checkboxes are in `PLAN.md`. Until the rebuild
ships, PLAN.md is the source of truth for scope; update it when a decision changes.

## Where we left off (2026-10-18)

- Phase 0: done. The old GitHub repo is now `fountain-buddy-legacy` (private, archived),
  and every leaked secret has been rotated or revoked. Channel renamed `#tray-feeder`.
- Phase 1: done. Fresh public repo, `.env` on the new key names, `check` passes.
- Phase 2: done. v1's labels are in `data/fountain_buddy.db` (3,501 with crops).
- Phase 3: done. BioCLIP 2 head + zero-shot (see "Model choices"). The fine-tuned
  YOLO26s detector was rejected: it learned v1's backgrounds and fails on the tray.
  Stock yolo26m@1280 stays.
- **The tray feeder was installed 2026-10-18.** Birds take days to discover a new
  feeder, so a quiet first few days is expected, not a fault. Camera motion detection is
  at maximum sensitivity (sensDef 1, i.e. 50/50 in the app) over the whole frame.
- Phase 4: done. Adam's first tap (on a TEST post) and a hand-wave motion test both
  worked end to end on 2026-10-18.
- Phase 6: done. Live under launchd since 2026-10-18 16:19 (see "Deploying").
  healthchecks.io was declined; liveness is the Discord `status` reply plus the
  camera-down alert (README, "Is it running?").
- First real birds: two Carolina Wrens at 18:28 and 18:29 on 2026-10-18, found by the
  detector and guessed right by the classifier.
- Phase 5: classifier learning loop live since 2026-10-18 22:46. It retrains a minute
  after answers stop, gated (see Conventions), and posts a weekly report on Sundays. A retrain
  after real taps was verified 2026-10-19. Left: the detector retrain on tray frames
  once there are a few hundred tray visits (PLAN.md).
- Night visitors: a mouse works the tray all night. It made 94 posts overnight
  2026-10-19/20, too many to answer one by one. **Infrared rule** (2026-10-20): the camera's
  night frames are pure greyscale (mean HSV saturation 0; daylight 38–70), so an infrared
  burst posts only if the classifier's first guess is a species or Squirrel. Otherwise
  it goes to `data/rejects/<day>/*-night.jpg`, and `status` counts it. Night isn't "no
  posts": the camera stays in infrared past sunrise, and a Carolina Wren came at 07:35
  in infrared. Replayed with the then-current head: all 109 infrared non-birds dropped,
  the wren kept.
- First Northern Cardinals: 2026-10-20 11:56, then 4 posts at 16:40. Soft focus at that
  distance (see the camera-placement log entry).
- **Known not-a-bird spots** (2026-10-19). In low light the tray's bracket kept scoring as
  a bird. That was 14 posts of the same box, (1728,1580)–(2138,1813), mostly at dusk. A
  detection whose box matches (IoU >= 0.5; 0.7 until 2026-10-20) a box Adam answered
  "Not a bird" in the last 30 days is now dropped unless the classifier's first guess is a species or Squirrel. A
  bird elsewhere in the burst beats any detection on a spot. Dropped frames go to
  `data/rejects/<day>/*-spot.jpg`, and `status` counts them. Replayed on all 34 live
  visits before deploying: every bracket post dropped, all 5 wrens kept; first live drop
  at 19:06 the same day.
  Loosened to IoU 0.5 on 2026-10-20 for an ivy sprig on the deck (bottom left) that
  sways: its repeats overlap each other at IoU 0.2–0.9. Overlap with the smaller box
  would be looser still, but in replay it dropped a wren standing inside the bracket's
  box, so it's plain IoU.

- **Repeats and auto-accept** (2026-10-29). Posts had reached ~240 a day (415 on
  10-29), mostly the same bird again or an obvious guess. Now (`pipeline.py`):
  - A burst whose first guess was posted in the last 5 minutes isn't posted. It goes to
    `rejects/<day>/*-repeat.jpg`, and `status` counts it. A different guess still posts
    after the 45 s cooldown. Replayed on 10-23..29: 1,682 posts became 658. A flat 5-min
    cooldown would have hidden 283 posts whose answer differed from the one before.
  - A species or Squirrel guess at >= 0.97 is posted as accepted (☑️, Change button only).
    At 0.97: half the posts; 6 of 600 answered were wrong, 5 of those should have been
    Skip, 1 the wrong species. **It is not a label** (table `auto_accepts`): it never
    trains, never makes a known spot, and isn't in agreement scores. It is published.
  - 1 in 10 of those (random) is a spot check, posted with the usual choices. The weekly
    report shows spot-check accuracy and how many auto-accepts were changed. If spot
    checks fall clearly below ~97%, raise the threshold. Spot checks say so (🔍) since
    2026-10-31: unmarked, a 98% post asking for a tap looked like a bug. Discord rounds
    percentages down, so "97%" only shows on an auto-accept (96.5-96.99% showed as 97%).
  - The weekly agreement now covers only posts that asked, so it drops relative to weeks
    before 10-29 (it lost its easiest half). Not a regression.
- **A new camera is coming** (Adam, 2026-10-29), for sharper images. When it's in:
  `camera-moved`, recheck the detector on the new view, and recheck the 0.97 threshold
  and repeat window, since confidence will shift with image quality.
- **Offline 2026-11-19 to 11-29: the Lumus Pro died** (last post 14:10 on 11-19; Adam:
  dead after resets, "maybe two years old"). The service was suspended 11-22 12:25. The
  HaLow camera ordered to replace it was returned without a trial (Adam changed his
  mind). Adam then ordered a Reolink RLC-811A (2026-12-02, below).
- **Back on the RLC-810WA since 2026-11-29 14:49** (Adam restored it, "I missed seeing
  the birds"). `.env` blocks swapped back (`CAMERA_*` is .249 again, `CAMERA2_*` the dead
  Lumus; the file before the swap is `data/.env.before-reolink-restore`), `camera-moved`
  at 14:48:51, `launchd/install.sh`, `service: running` at 14:49:00. First posts: a
  House Finch guessed Skip 68% at 14:49, then a House Sparrow 86%. View in the camera
  section.
- **Ordered 2026-12-02: a Reolink RLC-811A** (Adam; the 2026-11-16 shortlist was too
  pricey), for its 5× optical zoom. It's a Reolink, so `camera.py` needs no change.
  **It is wired only** (Ethernet, no Wi-Fi): PoE or 12 V DC. Specs in the camera
  section; setup concerns (network, night spotlight, zoom vs light) in the agent log,
  2026-12-02.

## Commands

```bash
uv sync                          # .venv, Python 3.13
uv run fountain-buddy check      # settings + camera login
uv run fountain-buddy run        # the service (camera, models, Discord), one process
uv run fountain-buddy status     # is it up? launchd state, last start, warnings, camera
uv run fountain-buddy train-head [--force]  # gated retrain (the service does this itself)
uv run fountain-buddy report     # the weekly agreement report, last 7 days
uv run fountain-buddy post-test IMAGE   # post a TEST sighting (source='test', never trained)
uv run fountain-buddy camera-moved [--at ISO] [--note TEXT]  # after a move: reset known spots
uv run fountain-buddy crop X1 Y1 X2 Y2 | --off   # detector looks only there (percent); restart after
uv run fountain-buddy publish [--no-upload]   # build the public page; upload if configured
uv run fountain-buddy import-legacy     # v1 import (idempotent; already done)
uv run fountain-buddy bakeoff [--detectors]   # Phase 3 comparisons -> data/reports/
uv run pytest                    # run before every commit
uv run ruff check . && uv run ruff format --check .
git config core.hooksPath .githooks   # once per clone: the secrets/data guard
```

## Deploying (Mini M4 Pro, LaunchAgent)

```bash
launchd/install.sh               # install, or reinstall after a code change (restarts it)
launchctl kickstart -k gui/$(id -u)/com.fountainbuddy.run   # restart only
launchctl print gui/$(id -u)/com.fountainbuddy.run | grep -E 'state|pid|runs|last exit'
launchd/install.sh uninstall
```

- App log: `data/logs/fountain-buddy.log` (rotating). launchd's own log
  (`~/Library/Logs/fountain-buddy.launchd.log`) gets warnings and up only.
- **A deploy isn't done until a fresh `service: running` line appears** after the restart.
  Check the log, not just `launchctl print`: under a pending permission prompt the process
  shows `state = running` while doing nothing.
- **Two macOS permissions are needed, and both attach to Homebrew's python binary**
  (`/opt/homebrew/Cellar/python@3.13/3.13.15/...`, which `.venv` points to):
  1. *Removable Volumes*, because the repo is on the external `Envoy` drive. Without it
     the process blocks silently at startup (TCC `AUTHREQ_PROMPTING` in
     `log show --predicate 'subsystem == "com.apple.TCC"'`) and writes nothing.
  2. *Local Network*, to reach the camera. Without it the camera connect fails with
     `[Errno 65] No route to host`.
  A `brew upgrade` that moves python to a new Cellar path will prompt again and pause
  the service until someone clicks Allow on the Mini. After any Python upgrade, re-run
  `uv sync`, `launchd/install.sh`, and check for the `service: running` line.
- **Homebrew `python@3.13` is pinned** (`brew pin`, 2026-10-18) so an upgrade can't
  silently move the binary the permissions are tied to. To upgrade on purpose:
  `brew unpin python@3.13 && brew upgrade python@3.13`, then `uv sync`,
  `launchd/install.sh`, and click Allow on the Mini twice.
- `install.sh` waits for `bootout` to finish before `bootstrap`. Without the wait, a
  quick reinstall fails with "Bootstrap failed: 5: Input/output error" and leaves the
  service **unloaded** (it happened once, 2026-10-18 16:27).
- It is a LaunchAgent (runs in Adam's login session). With FileVault on, nothing could
  start before login anyway, so after a power cut it starts once Adam logs in.
- Only one copy may run. Two would double-post and fight over button taps, so stop any
  `fountain-buddy run` in a terminal before installing.

## The public page (adamwitwer.com/birds/)

`fountain_buddy/publish.py` renders answered sightings into static files in
`data/site/birds/` and uploads them. The service runs it a minute after answers stop,
just before the retrain, and once at startup. Started 2026-10-22.

- **Only answers and auto-accepts are published.** A visit appears only if its current
  label, or else its auto-accepted guess, is a species or Squirrel. Skip, Not a bird,
  unanswered posts, unanswered spot checks and TEST posts never do. Auto-accepts are
  posted in Discord too, so Adam has seen every public photo. A relabel with Change takes
  it off at the next publish. An auto-accept also wakes the publisher (the retrain that
  follows finds no new labels and does nothing).
- **A visit is a run of one visitor** with no gap over 10 minutes, shown by its frame
  with the highest detector confidence. The page shows the last 10 days of visits, plus
  each visitor's best photo ever, which stays after its visit ages out.
- **Full frame for the big photo; a loose crop for thumbnails.** The bird is too close
  for the lens, so tight crops are blurry; the full scene at 1280 px looks fine. Revisit
  after the camera moves back (birds get smaller in frame). It moved 2026-10-23: a
  cardinal is now ~100 px wide in a 1280-px full frame, so a loose crop may be better.
  Pillow writes no EXIF.
- **The guess shown is the visit's best photo's**, made before the answer existed.
- **Upload:** `FB_PUBLISH_DEST` in `.env`, e.g. `nfsn:/home/public/birds`, where `nfsn`
  is a Host in the Mini's `~/.ssh/config` with its own key. Empty means build only.
  `publish._target` refuses any path not ending in `/birds`, because the push deletes:
  after uploading images and then the page, it removes images in `birds/img/` the page
  no longer uses (only names like `123.jpg` / `123-t.jpg`). Nothing else on the web host
  is touched; the homepage repo's `deploy.sh` never uploads `/birds/`.
- **The homepage owns the look.** The page links `/css/site.css` from the homepage, then
  its own `birds.css` (`fountain_buddy/site/`). No inline script or style, because the
  host serves it under the homepage's strict CSP.
- A failed publish logs, posts one ⚠️ in Discord, and retries after the next answer.

## Conventions

- **This repo is public, and the last one leaked every secret.** v1 committed launchd
  plists with secrets inline in `EnvironmentVariables` (`18cca1d`, 2025-08-03), which went
  unnoticed for 14 months. So:
  - Secrets live only in `.env` (mode 600), read at runtime. A launchd plist never
    contains a secret; only a `*.plist.example` template is tracked.
  - `scripts/hygiene.py` fails if the git index holds a forbidden path (.env, db, images,
    weights, plists, `data/`) or any file containing a `.env` value or a Discord token or
    webhook. It runs in `tests/test_hygiene.py` and the pre-commit hook. Don't weaken it
    to get a commit through; fix the commit.
  - Never print a secret to the terminal or a log. Check with `bool(settings().x)`.
  - Keep Tailscale addresses and other network details out of this repo. LAN addresses
    for the camera are fine.
- **Data lives in `data/`** (gitignored): `images/`, `fountain_buddy.db`, `models/`, and
  `legacy.db` (v1's database, read-only source for the import). `rejects/<day>/` is
  kept 2 days (pruned at 8 pm and at startup). The Envoy drive is backed up to Dropbox
  as the shared folder "Envoy", so each night's prune of thousands of rejects shows up
  as a Dropbox "you deleted N files" email (first noticed 2026-11-06). Since 2026-11-08
  the image folders (`images`, `rejects`, `previews`, `crops`, `detector`, `embeddings`,
  `nabirds`, `site`, v1's image sets, and both venvs) are left out of that backup, in
  `/Volumes/Envoy/.dbxignore` and with the `com.dropbox.ignored` attribute. Adam: losing
  the photos to a disk failure would be fine. The database, models and logs are still
  backed up. A new image folder under `data/` needs adding there too.
- **Human labels and model output are stored apart.** A prediction is never promoted to
  a label. Labels come only from a human action in Discord.
- **Species names are canonical** (`fountain_buddy/species.py`): title case, spaces. Map
  anything typed or imported through `species.canonical()`. `Skip` means "unusable
  photo": it trains the not-usable class but is never a sighting. The Discord dropdown
  holds at most 25 options.
- **Settings are read lazily** through `config.settings()`, never captured at import.
- **Build `Service` inside the event loop.** reolink_aio's `Host` creates an aiohttp
  connector in its constructor, which needs a running loop. Constructing it outside one
  crashed both `post-test` and `run` on the first try.
- **Model pointers, not hard-coded paths.** `data/models/head.json` names the current
  classifier head (hot-reloaded). `data/models/detector.json` names the detector weights,
  imgsz and conf (read at startup; default yolo26m@1280, conf 0.1), and optionally a
  `region` (`{"box": [x1, y1, x2, y2] as fractions, "set_at": ISO}`, written by
  `fountain-buddy crop`). The detector then looks only inside the box. Crops and boxes
  stay in full-frame pixels. A camera move recorded after `set_at` switches it off.
  Ultralytics weights live in `data/models/`, never the repo root.
- **Write plain Python ints to SQLite.** numpy integers are stored as 8-byte BLOBs and
  silently break comparisons (it happened to the crop coordinates on 2026-10-18).
- **Never trust a single motion source.** Push events can drop, so `camera.watch` also
  polls motion state every 3 s. Only the initial state push has been seen so far; check
  the first real motion in the log.
- **Python 3.13, uv-managed.** No TensorFlow. PyTorch on MPS.
- **Measure models on our own photos, split by time** (older to train, newer to test). A
  retrained model replaces the current one only if it scores at least as well.
  - For the classifier, `classifier.retrain` enforces that. Both heads are fit without
    the gate set (the newest 20% of labels the current head had) and scored on it.
    "Worse" is a paired sign test on the gate crops: reject if the crops that got
    worse outnumber the ones that got better beyond chance (one-sided p < 0.01), or if
    the net drop is over 2 points, on top-1 or top-3. Until 2026-10-22 it was a fixed
    0.5-point margin. That stalled learning: one new answer flipped 11 of 723
    coin-flip crops (9 worse, 2 better; p 0.03, 1 point), and every answer after it was
    rejected too. Every attempt goes in the `trainings` table, with the flip counts.
  - The weekly report's agreement is the honest live score: every guess was made
    before its answer existed. Judge the model by that, not by held-out numbers.
- Run `pytest` before every commit. After a search-and-replace edit, grep to confirm it
  landed.

## Model choices (Phase 3, 2026-10-18)

Measured on our own labeled crops, time split (train through 2025-08-12, test the newest
701 crops, 2025-08-12 to 2025-10-07). Full tables are in `data/reports/`; rerun with
`fountain-buddy bakeoff` and `fountain-buddy bakeoff --detectors`.

**Classifier: BioCLIP 2, frozen, plus a logistic-regression head** trained on our
labels plus NABirds crops (weight 0.5, C=30), blended with BioCLIP 2 zero-shot
(geometric mix, alpha 0.3) over the species part of the distribution.

| variant | top1 | top3 | birds top1 | macro recall | ECE | skip recall |
|---|---|---|---|---|---|---|
| v1 EfficientNet (baseline) | 7.3% | | | | | |
| BioCLIP 2 head, local + NABirds | 81.7% | 98.4% | 91.5% | 85.7% | 0.036 | 53.6% |
| BioCLIP 2 head + zero-shot 0.3 (**chosen**) | 81.5% | 98.3% | 91.5% | 87.6% | 0.027 | 52.5% |
| BioCLIP 2 zero-shot only, birds | 92.7% | 96.5% | 92.7% | 91.9% | 0.033 | n/a |
| DINOv3-L head, local + NABirds | 83.7% | 98.1% | 91.3% | 83.1% | 0.018 | 61.9% |
| BioCLIP 2 + DINOv3-L concat head | 82.9% | 98.9% | 90.8% | 82.5% | 0.027 | 60.2% |

- BioCLIP 2 identifies species best, and its zero-shot is strong enough (92.7% on our
  birds with no training) to cover species with no local labels (goldfinch, junco).
- **Skip is the weak spot** for every model (52–62% recall). Some of that is label
  noise: Skip was a judgment call. Every photo goes to Discord anyway, so a missed Skip
  costs one tap.
- DINOv3 helps Skip a little, but a second ViT-L on every frame wasn't worth +1 point.
- House Sparrow recall (80%) loses mostly to Skip. Song Sparrow (5 test crops) was 0%.

**Detector: off-the-shelf COCO YOLO is the bottleneck.** Recall of the bird the human
labeled (IoU >= 0.3 with v1's drawn box) on 400 labeled 4K photos:

| detector | conf>=0.25 | conf>=0.1 | conf>=0.05 | ms/frame (M4 Pro, MPS) |
|---|---|---|---|---|
| yolov8n@640 (v1) | 42.2% | | | 7 |
| yolo26s@1280 | 45.2% | 57.8% | 63.8% | 21 |
| yolo26m@1280 | 54.2% | 64.5% | 70.8% | 43 |
| yolo26l@1280 | 43.5% | 51.8% | 58.5% | |

COCO birds score 0.15–0.3 on these frames, and some are called "cat". v1 got by
because its burst kept the best of 5 frames at a low threshold.

**Those frames have v1's green boxes drawn on them, and the boxes hurt stock YOLO.** With
the boxes inpainted out (623 held-out frames, `data/reports/detector-finetune-*.md`):

| detector | recall @0.5 | @0.25 | @0.1 | ms |
|---|---|---|---|---|
| yolo26s@1280 stock | 67.1% | 82.2% | 90.0% | 21 |
| yolo26m@1280 stock (**chosen**) | 85.2% | 92.9% | 94.9% | 43 |
| yolo26s@1280 fine-tuned on v1 boxes | 99.5% | 99.7% | 99.8% | 21 |

**The fine-tune was rejected anyway.** Every v1 frame came from the old fountain and
peanut-feeder views, so the test set shared their backgrounds. On the tray scene (2
wren visits, 69 empty frames) it missed one wren, scored the other 0.18, and fired on
the white cable bundle at up to 0.27. Stock yolo26m found both wrens (0.19, 0.45) and
nothing on the empty frames. Lesson: **a detector test set must include the current
scene.** Retrain on tray frames once they exist (PLAN.md, Phase 5). Our fine-tuned
weights use class 0 for "bird", stock COCO uses 14; `Detector` reads it from the
weights' names.

## The camera (Tray Feeder)

Reolink RLC-810WA at 192.168.50.249, 4K (3840×2160) on Wi-Fi, firmware v3.0.0.4348.
Learned from v1 and the 2026-10-18 probe:

- Built-in AI detects people, vehicles and dog/cat. **There is no bird class**, so
  camera AI alone can't trigger on birds; motion plus our own detector does.
- v1 polled `GetMdState`/`GetAiState` every second over HTTP and ended in an endless
  "please login first" loop (token invalidated, never re-acquired). Use push events
  (Baichuan, port 9000, via `reolink_aio`) and re-login on auth errors.
- HTTP `Snap` returns a full 4K JPEG (~0.8 MB). RTSP is on 554.
- **Moved 2026-10-23 10:47-10:51** (offline while moving): higher, to the side and further
  back. The tray is now a small target right of center (~360 px wide at 4K, was ~1,230),
  and the frame is rolled ~25 degrees. Cardinal crops went from ~900-1,200 px to ~300-400 px
  but are in focus. The first four new-view cardinals were guessed at 90-97%. Recorded with
  `camera-moved`, so known spots from the old view stopped counting (61 were live).
- **Moved again 2026-10-23 16:04-16:22** (Adam: the second spot was too far). Midway: lower
  and closer, looking across the deck at the tray's face. The tray is ~750 px wide at 4K,
  center of frame, still rolled ~25-30 degrees. Seeds are soft (the fixed focus is set
  further out; the bushes behind are sharper), but BioCLIP sees crops at 224 px, so a
  soft 500-px bird may classify as well as a sharp 350-px one. Nine posts from the
  install itself (hands, legs, a drill, 16:08-16:20) were left before the recorded
  move time, so answering them can't create known spots.
- **Moved again 2026-11-01 12:36-12:46** (offline while moving; recorded with
  `camera-moved` at 12:36), for sharper images while the new camera waits on a cord
  adaptor (about a week). Now on the fence, looking along it, further back and **level**
  (no roll). The tray is a small target right of center (~510 px wide at 4K), with the
  whole holly and the patio behind. The first titmouse after the move (crop ~440 px)
  looked clearly sharper than that morning's birds. A dead leaf caught in the top of
  the holly scored as a bird twice in the first 15 minutes; answering it "Not a bird"
  makes it a known spot.
- **Peanut feeder back in frame** (2026-11-01 afternoon), hung in front of the holly so
  foliage, not the patio, is behind it. **The camera was re-aimed 16:38:40-16:39:53**, on purpose, to fit both feeders,
  while it was lowered (recorded at 16:39:50, after the hands-and-phone frames): tilted
  up and rolled ~15 degrees again, the house and patio top left, the peanut feeder left
  of center (~5-40% down), the tray lower middle. Both feeders fit one box of roughly
  x 22-62%, y 15-85% that leaves the patio out: the planned detector/publish region,
  once a few days of detections confirm it.
- **Moved again 2026-11-07 13:31-13:39** (offline 13:31-13:37, then adjusted by hand
  until 13:39:08; recorded at 13:39:30), for sharper images while the new camera still
  waits on hardware. Now across from the fence, looking at its face, close to level.
  The tray is seen from the side, nearly edge-on (~375 px wide at 4K, 44-53% across,
  ~43% down), so a bird low in the seed may hide behind the rim. The peanut feeder hangs
  left of it against the holly (~26-33% across, 24-59% down). Plain fence boards behind
  the tray. The house's door and a covered grill are at the far left. Both feeders fit
  in about a third of the frame's width, so a detector crop would nearly restore full
  resolution. **Detector crop** built and deployed 2026-11-07 with no box set (`crop`,
  see Conventions). Next: after 2-3 days of birds at both feeders, draw the box from
  their detections plus a margin. Replay that period's frames with and without it, and
  set it only if it misses nothing the whole frame found. Then use the same box for the
  public page's big photos.
- **Trial: Reolink Lumus Pro at 192.168.50.47** (2026-11-14, one day; Adam: the RLC-810WA
  "wasn't fit for purpose", and it had been unreachable since before 12:00 that day).
  Named "Bird Baths", firmware v3.2.0.4243, 4K, push events on port 9000 like the old one,
  motion sensitivity already at max (50). Switched by swapping the `CAMERA_*` and
  `CAMERA2_*` blocks in `.env` (the old camera's settings are now `CAMERA2_*`; the
  pre-trial file is `data/.env.before-lumus-trial`), recorded with `camera-moved` at
  12:16:09, live 12:16:17. View: close and nearly top-down onto the tray, which fills the
  middle third of the frame (~1,300 px wide at 4K), with leaves, ivy and the deck around
  it. Overlay reads "Bird Baths" bottom right. **Day/night is set to `Color`, not Auto**,
  with the spotlight off, so night frames may not be greyscale and the infrared rule may
  not fire. Watch the overnight post count. To revert: swap the blocks back, run
  `camera-moved`, then restart.
- **Lumus Pro moved 2026-11-16 ~15:38-15:57** (offline while moving; recorded with
  `camera-moved` at 15:57). Now on the fence looking along it: the tray is small, left of
  center (~300 px wide at 4K), with the holly and grill at left and fence boards filling
  the right half. First bird a cardinal at 16:00. Sharpness on both Lumus views: up close
  (11-15 noon) the seed is fairly crisp but a dove's body is soft, so the bird sat in
  front of the fixed focus. Far (11-16 16:00, near dusk) a ~150 px cardinal and even the
  still fence boards have a smeared, painterly look: small-sensor noise reduction in low
  light, plus motion blur. Adam: "I can't seem to get sharp images with these Reolink
  cameras"; shopping for a different camera (see the agent log, 2026-11-16).
- **The Lumus Pro died around 2026-11-19 14:10** (unreachable; resets didn't help).
- **Ordered 2026-11-22: a Wi-Fi HaLow (802.11ah) mini camera kit**, due
  2026-11-30. Adam's spec sheet is `new-camera-specs` in the repo root (untracked). The
  camera: 46×46×43 mm, 12 V DC, 3 W; 1/3" CMOS, 2288×1288 main stream @ 15 fps
  (H.265/H.264), 4CIF sub-stream @ 25 fps; 2.5 mm F1.4 fixed board-mounted lens, 120°
  horizontal; 940 nm IR (< 1 m), auto IR-cut; mic. A separate receiver with RJ45 and
  802.3af PoE bridges it to the LAN (HaLow range up to 200 m line of sight). Protocols
  include HTTP and RTSP; no ONVIF and no snapshot URL listed, so plan on reading frames
  from RTSP and doing our own motion detection on the sub-stream. Unknowns until it
  arrives: the RTSP URL and login, whether there's a snapshot URL, the stream bitrate
  over HaLow, and whether the lens can be refocused or swapped (see the agent log,
  2026-11-22). 940 nm IR gives greyscale night frames, so the infrared rule should
  still hold. **Returned before testing** (Adam, by 2026-11-29).
- **RLC-810WA back 2026-11-29** (recorded with `camera-moved` at 14:48:51), facing the
  fence square on, level, fisheye bowing the boards. The tray hangs on a post right of
  center (~360 px wide at 4K, ~57-66% across, ~52% down), seen slightly from above.
  Fence boards fill the frame; two bare saplings in front (left edge, and right of the
  tray), ivy at the bottom. No peanut feeder in view. The fence boards and knots look
  crisp in the 14:48 frame (overcast afternoon), but a finch on the tray is ~130 px long
  and soft, like the Lumus far view. Same "Tray Feeder" overlay as before.
- **Moved closer 2026-11-30 08:42-08:56** (offline ~08:42-08:44, tray refilled 08:54;
  recorded with `camera-moved` at 08:56:30). The tray is now ~470 px wide at 4K, ~35-48%
  across and ~53-65% down, seen from above and to the side. The frame is rolled ~30
  degrees: the fence top runs diagonally across the top, with sky top left and a bush
  at right. First bird after the move: a Tufted Titmouse at 08:56:48, ~200 px across
  (about 1.5× yesterday's finch), motion-blurred but larger. The seed looks crisper.
  That rolled view lasted only ~08:56-08:58: by 08:59:07 the roll was fixed (level, tray
  ~440 px, ~59-71% across, the fence top and sky across the top). Recorded at 08:59:00.
- **Re-aimed 2026-11-30 ~10:03-10:10** (Adam: "angle improved at 10:10"; recorded at
  10:10:00). Level, the tray post just left of center, the tray ~480 px wide at 4K
  (~45-58% across, ~42-47% down), seen side-on, so seed low in the tray hides behind
  the rim. The sky is nearly out of frame; fence boards fill it, with a sapling right
  of the tray. First birds: House Sparrows on the rim at 10:12 (~150-190 px, some
  motion blur, back streaks readable) and one on the sapling at 10:11 (~110×230 px,
  fairly crisp). Colors look cooler than earlier this morning (auto white balance).
- **Coming: Reolink RLC-811A** (ordered 2026-12-02). From reolink.com: 1/2.8" CMOS,
  3840×2160 @ 25 fps; motorized 2.7-13.5 mm lens, F1.6-3.3, 105°-31° horizontal;
  Ethernet 10/100 only, PoE 802.3af or 12 V DC 1 A (< 12 W, adapter sold separately);
  850 nm IR (4 LEDs) plus a 450-lumen white spotlight that by default turns on with
  motion at night; person/vehicle/pet detection (no bird class); HTTP and RTSP, no
  ONVIF listed, and some ports may be off by default (Network > Advanced > Port
  Settings). Autofocus and minimum focus distance aren't stated.
- Frames carry burned-in overlays: date/time top center, a Reolink watermark top left,
  "Tray Feeder" bottom right. The view is fisheye-ish.

## Legacy (v1)

v1 lives at `/Volumes/Envoy/apps/fountain-buddy-legacy` (local checkout, with NABirds and
the old training sets) and `github.com/adamwitwer/fountain-buddy-legacy` (private,
archived). Facts about its data that matter for the import:

- `data/legacy.db` has 7,884 visits (2025-06-28 to 2025-12-26). A row is human-verified
  when `confidence = 1.0`: 3,636 rows, 379 of them "Skip". Labels include strays like
  `Skiip`, `Blue_Jay` and `Unknown; Not A Bird`.
- Saved JPEGs have the YOLO box and label **drawn into them**. Cut training crops from
  inside the drawn box.
- `image_path` values are relative to v1's root (`bird_images/...`), now under
  `data/images/...`.
- Rows from Dec 2025 tagged `fountain` were taken by the Peanut Feeder camera (its
  overlay says so).
- v1's classifier agreed with Adam in 25 of 549 posts in Aug 2025. Don't use its
  `ai_species` column as anything but a baseline.

## Agent input log

Suggestions, concerns and opinions from agents, with their status. Newest first. Status
is one of: open / adopted / declined / done.

| Date | Input | Status |
|------|-------|--------|
| 2026-12-02 | The Reolink RLC-811A (Adam's pick; the 11-16 shortlist was too pricey). Good: it has the spec that matters most, optical zoom (2.7-13.5 mm), so the camera can sit back where focus is easy and still fill the frame with the tray. It's a Reolink, so `camera.py` works unchanged (push events, `Snap`): only `.env`, `check` and `camera-moved`. At full zoom (31°) a ~21 cm cardinal spans about 1450/d px: ~730 px at 2 m, ~490 at 3 m, ~360 at 4 m (the 11-30 view gives sparrows ~150-190 px). Depth of field at 13.5 mm F3.3 focused at 3 m is roughly 2.6-3.6 m, plenty for a tray. Concerns: (1) **Wired only.** Adam ruled out a cable run on 11-16, so it needs either a run (most reliable) or, at the fence, its 12 V adapter plus a Wi-Fi client bridge (GL.iNet in WDS/client mode, not Repeater, so the Mini can reach it). (2) The sensor is still small (1/2.8"; the shortlist's was 1/1.8"), and the aperture closes from F1.6 to F3.3 at full zoom, about 2 stops less light. Dusk and overcast frames will get slower shutters and more noise reduction (the Lumus's smear). Zoom only as far as needed for the tray to fill ~1/3-1/2 of the frame width, and compare a dusk frame at two zoom levels. (3) The white spotlight turns on with motion at night by default. That makes night frames color, so the infrared rule stops firing and the mouse posts all night again. Turn the spotlight off (IR, black-and-white night). Also: set focus at the tray's distance in the app and check it after the first day/night switch (focus can shift under IR); give it a DHCP reservation; if `check` can't connect, enable HTTP/HTTPS in Port Settings. With the zoom framing the tray, the detector crop (11-07) has little left to gain. On arrival the 10-29 checklist applies: `camera-moved`, then recheck the detector, the 0.97 threshold and the repeat window. Adam: exploring both a cable run (outdoor-rated cable plus a PoE injector) and the bridge. For the run: solid copper, not CCA (copper-clad aluminum drops PoE voltage); direct-burial rated if buried; an 802.3af 48 V *active* injector (Reolink says passive won't work); 100 m maximum. | open |
| 2026-11-22 | The HaLow camera (ordered after the Lumus died). Good: it fixes reach and power (12 V at the fence, a PoE receiver at the house, no cable run), it's tiny enough to mount right at the tray, it has RTSP, and its IR is invisible 940 nm. Concern: on paper it's the opposite of the 2026-11-16 advice, a wide 2.5 mm/120° lens on a 1/3" 3 MP sensor, so sharpness depends entirely on sitting close. A ~21 cm cardinal spans about 2288 × 0.21 / (3.46 × d) px: ~280 px at 0.5 m, ~140 px at 1 m (the Lumus far view gave ~150 px). Fixed focus at F1.4 has a hyperfocal distance near 1.1 m, so if it's set there, things are sharp from ~0.55 m out and softer closer. So: mount it about 0.5-0.7 m from the tray, with the tray in the middle (120° distorts at the edges). If the lens is a standard M12, it can be refocused to the tray's distance, or swapped for a 4-6 mm M12 lens so the camera can sit further back (check that the IR-cut filter is on the board, not the lens). Set the highest bitrate HaLow will carry, since compression smears fine feathers. Code: a second backend in `camera.py` behind the same `connect`/`burst`/`watch` interface, with frame-difference motion on the sub-stream and bursts from the main stream (best frames by sharpness, since video gives many). The detector gains: 2288 px is downscaled less than 4K was (1.8× vs 3×). Adam: wait, and test the camera first (it can go back), then build the backend. 2026-11-29: returned before testing; back on the RLC-810WA. | declined |
| 2026-11-16 | Camera requirements, asked by Adam. Networking: local LAN access with no cloud needed, RTSP (required), ONVIF motion events or an HTTP full-res snapshot (nice), wired PoE preferred over Wi-Fi, fixed address. A non-Reolink camera needs a second backend in `camera.py` (RTSP frames, plus ONVIF events or our own motion detection on the sub-stream), so the reolink_aio dependency stops being a constraint. For sharpness, the specs that matter are optical zoom or varifocal (so the camera can sit back where focus is easy and still fill the frame), sensor size (1/1.8" or larger) and shutter control, not 4K. Both Lumus views were soft for different reasons (see the camera section). Adam: power at the fence yes, PoE cable run no for now (maybe later). So: Wi-Fi. Options: a PoE camera behind a PoE injector and a Wi-Fi client bridge at the fence (no cable run to the house), a Wi-Fi camera with optical zoom, or the Pi 5 with the HQ Camera. Shortlist for the bridge option: EmpireTech (Dahua OEM) IPC-T54IR-ZE-S3 turret (1/1.8", 4MP, 2.7-12 mm motorized, IR) for 2-3 m from the tray, or IPC-B54IR-Z4E-S3 bullet (8-32 mm) for 4-6 m. Avoid WizColor/TiOC models (white light at night breaks the infrared rule) and Hikvision 2646G2 (1/3"). Bridge: a GL.iNet travel router in Extender/WDS mode, not Repeater (NAT). Power the camera from 12 V DC if the model takes it, so no injector. 2026-12-02: the shortlist was too pricey; Adam chose a Reolink RLC-811A (5× optical zoom). The networking advice still applies (see 2026-12-02). | declined (shortlist) |
| 2026-11-07 | Crop the detector to the feeders. YOLO sees the 4K frame at a third of its size, and the patio, house and grill can only cause false alarms. The face-the-fence view puts both feeders in about a third of the width, so a crop gives birds ~2.5-3x the pixels. Built switched off, as a `region` in detector.json tied to the view (a later camera move turns it off), so a box from an old view can't hide birds. Box to come from real detections and a replay, not a guess (Adam agreed). | open |
| 2026-10-29 | Adam: too many repetitive or obviously right posts; raise the cooldown and auto-approve above ~96%. Agreed, with changes: hold back a repeat of the *same guess* within 5 min rather than every post (several species share the tray), and auto-accept at 0.97 without making it a label. Training on its own guesses would teach the model its mistakes, and the head learns little from crops it already gets right. Spot-check 1 in 10 so accuracy at the top stays measured as retrains shift calibration. Adam chose 5 min, 0.97, publish auto-accepts, spot checks. | done |
| 2026-10-22 | Public page at adamwitwer.com/birds/, built here and pushed over SSH (like Watchlog from the Pi). Publish only human-answered species so nothing unchecked goes public; group bursts into visits (one titmouse made 22 posts in an hour); show the full frame, since crops are out of focus; show the AI's guess beside the answer, since the misses are the fun part. Keep 10 days plus each visitor's best (Adam). Later: let Adam pick a visitor's best photo in Discord; detector confidence sometimes picks a well-camouflaged dove. | done |
| 2026-10-22 | The 0.5-point gate margin rejected ordinary refit wobble: one Tufted Titmouse answer flipped 11 of 723 gate crops, nearly all coin-flips into or out of Skip. Replaced with a paired sign test (p < 0.01) plus a 2-point backstop. The gate exists to catch floods of bad answers or a bug, which flip many crops one way; a single mis-tap is below the noise and is fixed with Change. The Discord alert now says the answers are kept rather than hinting at a mis-tap. | done |
| 2026-10-20 | Handle the night mouse by camera mode, not by clock or by more answers. Infrared frames are exactly greyscale, so the signal is free and needs no sunrise table. Infrared posts need a species as first guess. Dropping every infrared burst would have lost a 07:35 wren. Answering each mouse "Not a bird" doesn't stop posts, because a moving mouse never matches a known spot. Rejected frames are kept in `rejects/` if a missed night bird ever needs checking (7 days; 2 since 2026-11-08). | done |
| 2026-10-19 | Adam is weighing a new camera placement (or camera): the tray is too close for the fixed-focus lens to focus. Until it's settled, hold the detector retrain on tray frames. After a move: clear the known not-a-bird spots (their boxes belong to the old view), keep the classifier's tray labels (birds look the same), and compare crop sharpness before and after. A replacement should be a Reolink if possible, since `camera.py` relies on reolink_aio for motion events. 2026-10-21: Adam plans to move it higher, to the side and further back (same camera). The infrared rule doesn't depend on the view, so the mouse stays handled through the move. 2026-10-23: moved; spots reset with `camera-moved`. Suggested leveling the ~25-degree roll. Moved again the same day to a middle distance (tray ~750 px; see the camera section). Still to do: compare guess accuracy and crop sharpness after a few days of new-view answers, then start the detector retrain on new-view frames once placement is final. 2026-10-29: Adam is waiting on hardware for a different camera, for sharper images; hold the detector retrain until it's in. 2026-11-01: moved the current camera to the fence (level, tray ~510 px) while the adaptor for the new one is a week out. Check guess accuracy, auto-accept rate and crop sharpness on this view after a few days. 2026-11-07: moved again, to face the fence (tray side-on, ~375 px); the same checks apply to this view. | open |
| 2026-10-19 | Drop detections at known not-a-bird spots rather than raising the detector threshold or trusting the classifier alone. The bracket scored up to 0.44, above two real wrens (0.23, 0.27), so no threshold separates them. And "classifier says Not a bird" alone would hide a dim bird it gets wrong. Requiring both the spot (from Adam's answers) and a non-species guess keeps a cardinal on the bracket visible. | done |
| 2026-10-18 | Retrain after every answer (debounced 60 s), not nightly. A whole retrain takes ~3 s, so there is no reason to make new tray species wait a day. The gate compares like with like (same held-out rows, neither model trained on them) instead of each head's own held-out score, which would drift as tray photos (a harder, newer scene) take over the test split and then block learning for no real reason. | done |
| 2026-10-18 | Tray answers carry the same weight as v1's 3,489 legacy answers, so the new scene is ~0.1% of the training set at first. If the weekly report shows tray agreement lagging, up-weight live labels (e.g. ×3) and let the gate judge it. | open |
| 2026-10-18 | Night IR frames trip motion at max sensitivity (about 55 empty bursts after dusk on day one). Harmless: no posts, ~0.2 s of compute each, rejects pruned after 7 days (2 since 2026-11-08). Could skip bursts while the camera is in night mode if it ever matters. | done (2026-10-20, see the 2026-10-20 entry) |
| 2026-10-18 | Liveness: suggested healthchecks.io (it catches a dead Mini, which nothing on the Mini can report). Adam: overkill. Instead the bot answers `status` in Discord, and `fountain-buddy status` covers the terminal. Known gap: if the whole Mini or the service is down, nothing posts, so a silent channel for days during busy bird season is the hint to type `status`. | declined (healthchecks); done (status) |
| 2026-10-18 | Start a fresh public repo instead of rewriting v1's history. A force-push leaves the old commits reachable by SHA on GitHub, and rotating the secrets is the real fix anyway. v1 was renamed `fountain-buddy-legacy`, made private and archived. This repo took the name. | done |
| 2026-10-18 | Replace the TF CNN with frozen foundation-model features plus a small classifier trained on Adam's labels. The CNN was trained mostly on NABirds' professional photos and failed on the feeder camera. A small head retrains in seconds, so the model can learn after every few answers. BioCLIP 2 vs DINOv3 is decided by a bake-off on our data (Phase 3). | adopted |
| 2026-10-18 | Discord bot posts directly with buttons and a dropdown, tied to the message ID. This drops webhooks (two fewer secrets) and the filename-in-text matching. | adopted |
| 2026-10-18 | Drop Gmail; the daily summary moves to Discord. Telegram may replace Discord later, so keep the notifier behind a small interface. | adopted (Adam) |
| 2026-10-18 | Keep a NABirds subset for the tray species with no local labels yet (American Goldfinch, Dark-eyed Junco), as cold-start data. Archive the rest. | adopted |
| 2026-10-18 | Added White-throated Sparrow to the dropdown (a common winter ground feeder in Black-capped Chickadee range) alongside the Red-breasted Nuthatch Adam approved. | adopted (Adam, 2026-10-18) |
