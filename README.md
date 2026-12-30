# Arrow Pair

Swap two phrases to see whether a meaning survives in both directions. A reproducible lexical baseline makes every inference inspectable.

[Open Arrow Pair](https://winterlabs.srv1165436.hstgr.cloud/arrow-pair/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/arrow-pair/watch.html) · [Read the project notes](projects/arrow-pair/README.md)

[![Arrow Pair film poster](projects/arrow-pair/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/arrow-pair/watch.html)

Built for [SemEval 2027 Task 2 · DiCo-NLI](https://inigolopezgazpio.net/SemEval-2027-Task-2-DiCo-NLI/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/arrow-pair/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/arrow-pair/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py arrow-pair
```

To test the hosted app and film playback, run `python test/flows.py arrow-pair --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/arrow-pair/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/projects/arrow-pair/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/motion/arrow-pair) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/arrow-pair.mp4). The film’s SHA-256 digest is `651844f86786c8346ef96ca30019b60f6821d735cd32f4bc84e564204204e560`.
