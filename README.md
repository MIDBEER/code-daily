<p align="center">
  <img src="docs/images/banner.png" alt="Code Daily — learn JavaScript a little every day" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/javascript-vanilla-f7df1e-f0217e.svg" alt="JavaScript" />
  <img src="docs/images/badges/pwa-offline-5a0fc8-4809f6.svg" alt="Progressive web app" />
  <img src="docs/images/badges/cloudflare-workers-kv-and-cron-f38020-532d9c.svg" alt="Cloudflare Workers" />
  <img src="docs/images/badges/web-push-vapid-0a84ff-28d987.svg" alt="Web Push" />
  <img src="docs/images/badges/python-build-3776ab-4630f8.svg" alt="Python build" />
  <img src="docs/images/badges/checks-630-passing-2ea44f-403867.svg" alt="630 automated checks passing" />
</p>

Code Daily is a Thai-language JavaScript course packaged as a mobile-first web app, built for daily practice: one 25-minute unit on weekdays and a 5-minute review at weekends, over a 12-week syllabus. Every example and exercise runs and is checked right in the browser, a step tracer shows how each variable changes line by line, and errors are explained in plain Thai. A small Cloudflare Worker syncs progress between phone and computer and sends study-time reminders as push notifications.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/home.png" alt="Today screen: today's unit, daily and weekly rings, streak and the 12-week path" /></td>
    <td width="50%"><img src="docs/images/lesson.png" alt="Lesson view: a fix-the-bug exercise checked automatically, with passed and failed test cases" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/tracer.png" alt="Step tracer: highlighted line, variables by scope, call depth and output so far" /></td>
    <td width="50%"><img src="docs/images/errors.png" alt="Playground: a ReferenceError explained in Thai with the line number and tips" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Screenshots use demo progress data. The interface is in Thai.</sub></td>
  </tr>
</table>

## Features

| Area | What it does |
|---|---|
| Today | Shows today's unit and its time budget, rings for today and the week, the streak and overall progress; at weekends it switches to a 5-minute review |
| Placement test | A 25-minute diagnostic sets the starting point; a week is skipped only when every answer is right first time and its write-it-yourself task passes without hints |
| Lessons | A fixed 25-minute structure: recall warm-up, a mental picture with diagrams, runnable examples, common traps and three required exercises, plus optional bonus tasks, a C and Python comparison, real-work uses and summary cards |
| Exercises | Five types (write, fix the bug, fill the blank, order the lines with distractors, predict the output), checked automatically by test cases, expected output and required or forbidden patterns; hints open one at a time and the solution only after three attempts or all hints |
| Test-out | Skip a lesson you already know by passing its final write-it-yourself exercise |
| Step tracer | Steps forward and back through a program with a slider or autoplay, highlighting the current line and showing variables by scope, call depth and output so far |
| Thai error help | Turns common runtime and syntax errors into a Thai title, a link to the line and concrete tips |
| Review | Spaced-repetition flash cards (Leitner boxes at 1, 2, 4, 8 and 16 days) from finished lessons, plus one predict-the-output question |
| Playground | A free editor with run and trace; the draft is saved on the device |
| Friday projects | A larger task split into auto-checked steps; the learner publishes the result to their own GitHub repository and adds the link to finish |
| Sync | Pairs devices with a link or QR code and merges progress across phone and computer |
| Reminders | Push notifications at the study times, only on days with no study yet; weekend review reminder; a pause mode for exams or holidays silences reminders and keeps the streak |
| Pace check | A nightly check flags falling behind and asks the learner to pause, drop something else or slow down |
| Other | Light and dark themes, print a lesson, report a confusing section, export and import progress as JSON, and an in-browser self-test that runs every exercise |

## Highlights

**Safe in-browser code runner.** Each run starts a fresh Web Worker that is terminated after three seconds, so an infinite loop never freezes the page. The same runner core is used by the Node.js verification script, so an exercise behaves the same in tests as in the app. Curly quotes inserted by the iPhone keyboard are normalised before running.

**Step tracer.** The learner's code is parsed with acorn and a probe is placed before every statement without adding lines, so line numbers still match what the learner wrote. Each step records the variables visible in every scope (handling `let` and `const` before initialisation), the call depth and the output printed so far. Asynchronous code is detected and declined rather than shown incorrectly, and a test suite compares traced values with real execution.

**Content with quality gates.** Lessons are written in Markdown with custom blocks for exercises, quizzes, language comparisons and flash cards. The build refuses any exercise that lacks a solution, a checker, at least two hints, an alternative correct answer, a plausible wrong answer or an explanation. A verification pass then runs every solution and alternative (they must pass), every wrong answer and starter (they must fail) and every predict-the-output quiz (the answer key must match the real output).

**Web Push written by hand.** The Worker encrypts notification payloads (RFC 8291, aes128gcm) and signs VAPID tokens (RFC 8292, ES256) with the WebCrypto API and no third-party packages. A test decrypts the payload the way a receiving device would and verifies the signature. Subscriptions that the push service reports as gone are removed. Web Push replaced a third-party notification relay that rate-limited requests from shared Cloudflare egress addresses.

**Sync that never loses work.** Saves use revision numbers, so a stale device gets a conflict response and merges before retrying. The merge runs field by field: a passed exercise or a finished lesson stays done even when an older device syncs later. The sync key is compared in constant time.

**Offline first.** A service worker serves the app and lessons network-first with a cache fallback, keeps fonts cached, and never caches the sync API. The cache version is a hash of the build output, so every content update refreshes the cache.

**Testing.** 630 automated checks pass: 557 lesson checks, 33 tracer checks, 27 progress and pace-check checks and 13 Web Push checks.

## Tech stack

- **Front end:** vanilla JavaScript, HTML and CSS with no framework; an iOS-style interface; a lightweight code editor (a transparent textarea over a highlighted layer) that works with iPhone keyboards and Thai input
- **Code execution:** Web Workers, the acorn parser for tracing and syntax-error positions
- **Offline and install:** service worker and web app manifest
- **Back end:** Cloudflare Workers, Workers KV and Cron Triggers
- **Notifications:** Web Push with VAPID on the WebCrypto API
- **Tooling:** a Python build script, Node.js test scripts and Wrangler

## Architecture

```mermaid
flowchart LR
    MD["Lessons<br/>Markdown"] --> BUILD["Build step<br/>validate and bundle"]
    BUILD --> CHECK["Verification<br/>run every answer"]
    BUILD --> WK
    subgraph Device["Phone or computer"]
        UI["App shell<br/>today, lessons, review, playground"]
        RUN["Web Worker<br/>runner and tracer"]
        SW["Service worker<br/>offline cache and push"]
        LS[("Local storage<br/>progress")]
        UI --> RUN
        UI --> LS
    end
    UI <-->|"progress sync"| WK["Cloudflare Worker<br/>static app, API, cron"]
    WK --> KV[("Workers KV<br/>progress and subscriptions")]
    WK -->|"Web Push"| PS["Browser push service"]
    PS --> SW
```

Main parts:

- **App shell:** a hash-routed single page for today, lessons, review, playground, settings and self-test
- **Runner core:** runs code and checks answers; shared by the Web Worker and the Node.js verifier
- **Tracer:** acorn-based instrumentation that records each step
- **Error explainer:** maps browser error messages to Thai explanations
- **Progress core:** merge rules, streaks and the pace check; shared by the app, the Worker and the tests
- **Worker:** serves the app, the sync and push-subscription API, and the scheduled reminders and nightly pace check
- **Push module:** payload encryption and VAPID signing

## Roadmap

- [x] App, sync, reminders, tracer and review system
- [x] Placement test and weeks 1 to 4 of 12 (20 of 60 units: 91 exercises and 56 quizzes)
- [ ] Weeks 5 to 12: arrays, strings and objects, higher-order functions, searching and sorting, errors and classes, the DOM, async code and APIs, then TypeScript, Node.js and Git with a final capstone

## Notes

- Personal project, used for the author's own daily study.
- Screenshots show demo progress, not real study records.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
