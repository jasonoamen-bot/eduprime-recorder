# EduPrime Recorder

Records live LiveKit classes on servers that exist only around class time.

It was built for a German-language school whose classes were being recorded through LiveKit Cloud Egress. In September 2026 that cost $125.17 for 6,259 transcode minutes, out of a $158.37 invoice.

| Measured in production | Result |
|---|---|
| Classes recorded here, November 2026 | 194 of 216; the other 22 used paid LiveKit Egress |
| Server cost per recorded class-hour, first full morning (2 Oct 2026) | about $0.14, against about $1.20 for LiveKit Egress |
| Load test on a 4 vCPU server | about 0.55 cores per class on average, with 3 classes as the safe limit |
| Output | 720p, 24 fps, H.264 and AAC |

The $0.14 covers recorder servers on one morning. It leaves out the two small scheduler servers and any classes that fell back to LiveKit.

## How it works

```
class starts
    |
    v
LMS -- signed request, sealed room token --> recorder server
                                               |
                                               |-- Xvfb         virtual screen
                                               |-- PulseAudio   virtual sound card
                                               |-- Chromium     joins as a hidden, subscribe-only viewer
                                               '-- ffmpeg       films both into a fragmented MP4
                                               |
                         object storage  <-----'
                                               |
LMS <------------- signed callback ------------'

scheduler (every minute): timetable + server health --> create or delete servers
```

If every recorder is full or unreachable, the LMS can fall back to LiveKit Egress, so a class still gets recorded.

## Design decisions

**Servers follow the timetable.** The scheduler reads the real class timetable, starts servers shortly before they are needed, and deletes idle ones afterwards. The decision itself is a pure function in [`src/fleet/reconcile.ts`](src/fleet/reconcile.ts), with no network and no clock of its own, so each rule can be tested exactly.

**Automatic cleanup never cuts off a class.** A server that is recording is never treated as surplus. One that can't be reached is left alone at first, and removed only after it has stayed silent past a set limit. Only an explicit power-off by an admin can stop a recording in progress.

**A bug should cost dollars, not a bill.** There are hard limits on the total number of servers and on how many can be created in one pass. Stuck and forgotten servers are swept up.

**A second scheduler stands by in another region.** It acts only when the primary's heartbeat is more than 12 minutes old. In a real test, the primary was deleted and the standby took over after 15 minutes.

**Room tokens are sealed.** Recorder servers are short-lived and reached over plain HTTP. Requests are signed with HMAC, and the room token inside is encrypted with AES-256-GCM and bound to its job ID. See [`src/seal.ts`](src/seal.ts).

**A crash is not reported as a finished class.** The recorder separates "the class ended" from "we lost the recording", so the LMS can start a new part while the class is still running.

## What only showed up in real runs

- **The room token was visible in the video.** The browser's address bar was being filmed. Playwright ignored `--app`, so the recorder now starts Chromium itself and attaches over the debugging port.
- **A passing test had recorded silence.** The fake tutor never published audio because `getUserMedia` needs a secure context. The end-to-end test now fails on silence.
- **A 30-minute test died after 81 seconds and reported success.** Raw frames queued up until the container ran out of memory. The queue is now bounded and interruptions are reported as interruptions.
- **Laptop measurements were badly wrong.** They suggested about 4.3 cores per class. A rented server with a lightweight Go publisher measured about 0.55.

## Limits

- The load test used a stand-in class page, not the full production page.
- It depends on one cloud provider. Account limits and billing holds there have stopped new servers from starting, which pushed classes back to paid LiveKit recording.
- If a recorder crashes mid-class, expect to lose roughly one to two minutes before recording resumes.
- Output is 720p at 24 fps. Higher settings are configurable but need more CPU per class.

## Running it

```bash
npm ci
npm test            # 198 tests
npm run typecheck
```

The end-to-end test needs Docker. It records a local test page and checks the resulting file:

```bash
npm run image:prepare
docker build -t eduprime-recorder:dev .
npm run e2e
```

Fleet commands are dry runs unless `--apply` is given:

```bash
npm run fleet -- plan
npm run fleet -- status
npm run fleet -- tick
```

## Where to look

| Path | What it does |
|---|---|
| [`src/session.ts`](src/session.ts) | One recording: screen, sound, browser, ffmpeg, cleanup |
| [`src/manager.ts`](src/manager.ts) | Jobs, capacity, crash recovery |
| [`src/fleet/`](src/fleet) | Timetable demand, planning, server lifecycle, failover |
| [`tools/loadpub/`](tools/loadpub) | Lightweight Go publisher used for load tests |
| [`deploy/OPERATIONS.md`](deploy/OPERATIONS.md) | Plain-English operations guide |
