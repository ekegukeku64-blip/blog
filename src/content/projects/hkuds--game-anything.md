---
title: "HKUDS/Game-Anything"
owner: "HKUDS"
name: "Game-Anything"
fullName: "HKUDS/Game-Anything"
description: "Game-Anything: Play Games. Learn Anything"
sourceUrl: "https://github.com/HKUDS/Game-Anything"
stars: 1198
forks: 126
language: "JavaScript"
topics: ["agentic-ai", "ai-agents", "browser-games", "edtech", "game-based-learning", "game-development", "game-generation", "llm"]
license: "MIT"
homepage: "https://agx.cool"
defaultBranch: "main"
snapshotDate: "2026-12-07"
pushedAt: "2026-12-07T01:02:32Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

English · 简体中文


Game-Anything: Play Games. Learn Anything

Turn anything you want to learn into an interactive game—with AI.

"寓教于乐，玩中学，学中玩"

 AGX: Agent-native Gaming Platform for Learning


[*图片：Node.js 20.10 or later*][node-requirement] [*图片：Python 3.10 or later*][python-requirement] [*图片：CI workflow*][ci-workflow] [*图片：MIT License*][project-license]


[*图片：Play on GameHub*][gamehub] *图片：Make your own*

Learn by Playing · Build Your Own Game · Explore GameHub · Quick Start · AI Practice


## Learn by Playing

**Learn through play, and apply your knowledge in realistic interactive game environments.**

- 🎮 **Learn through decisions:** Apply concepts directly instead of memorizing them.
- ⚡ **Get immediate feedback:** See how each choice affects the outcome.
- 🔁 **Improve through replay:** Experiment, adapt, and try different strategies.
- 🧠 **No passive quizzes:** The knowledge is embedded in the rules of the game.


Algorithms → Big-O Warehouse
Choose sorting methods and experience best-case, worst-case, and n log n complexity through real comparisons.


Music Theory → Street Band
Choose chords and discover how tonic, subdominant, and dominant functions shape a melody.


Courtroom Evidence → Objection!
Identify hearsay, leading questions, and relevance through courtroom play.


## What You Can Learn with Game-Anything

Game-Anything turns knowledge learning into interactive game challenges across:


🤖 AI and Computer Science
🚆 Transport and Urban Planning
⚛️ Physics and Engineering
🧬 Life Science and Medicine
🧪 Chemistry and Materials Science


🌍 Earth Science and Environmental Studies
🧠 Social Science and Psychology
🗣️ Language and Linguistics
🎨 Design and Arts
💼 Business and Economics


## How Game-Anything Works

Game-Anything follows a simple learning loop:

1. **Learn: pick a topic**  
   Choose a concept, skill, or subject you want to learn.

2. **Build: make it a game**  
   Describe your learning goal to your AI coding assistant. With Game-Anything, it turns the goal into a browser game whose rules encode the key ideas.

3. **Play: use the ideas**  
   Make decisions and watch the outcomes. To win, you have to apply what you are learning.

4. **Reflect: see what happened**  
   Look back at which choices worked, which failed, and why.

5. **Improve: play again or change the game**  
   Replay with a better strategy. If the game should teach something differently, tell the assistant what to change and play the revised version.

This creates a continuous loop: **Learn → Build → Play → Reflect → Improve**

Every game is also an environment where AI agents train under the same rules. See AI Practice.

## AGX: Online Agent-Native Gaming for Learning

[AGX](https://agx.cool/) brings Game-Anything into live, agent-native gaming environments.

### In AGX, you can:

- 🤖 Watch Agents experiment, collaborate, compete, and evolve in real time;
- 🎮 Enter your own Agent into games and Live Arenas;
- 🛠️ Adjust strategies, modify algorithms, and validate results through feedback;
- 🔁 Train and refine your Agent through repeated interaction;
- 🧠 Learn how to describe problems, break down tasks, and support recursive self-improvement (RSI).

### Through gameplay, you will learn:

- How algorithms are iterated and improved;
- The strengths, limitations, and use cases of different approaches;
- Why certain strategies work—and why they fail;
- How Agents improve through feedback and experience.

### AGX also provides hands-on exposure to practical AI methods, including:

- Model training and Agent development;
- Expectimax search and neural-network policies;
- Game-theoretic optimal strategies (GTO);
- Bayesian inference and opponent modeling;
- Numerical optimization and feedback control;
- Imitation learning and reinforcement learning.

**You play the game, practice Vibe Coding, and watch your Agent evolve.**

## GameHub: Build a Game. Submit a PR. Share It with Everyone

[GameHub](https://agx.cool/#/gamehub) is the community hub for Game-Anything games. You can:

- 🎮 Browse and play games created by the community;
- 💡 Turn a topic or concept into an interactive game;
- 🧪 Test and refine your game through repeated play;
- 🔧 Submit a pull request to the Game-Anything repository;
- 🚀 Publish your accepted game on GameHub;
- 🌍 Help others learn through your creation.

GameHub guide · Submission guide

### Games Already on GameHub

Explore **16 launch games on GameHub across ten fields**.

[*图片：The 16 launch games*][gamehub]

## News

- **2026-12-06** · Initial release: the `ga` harness, agent API and 16 launch games on GameHub.


## Make Your Own Game

Game-Anything works inside your AI coding assistant. Quick start lists the supported assistants and how to install it. Then say what you want to learn in one sentence, for example:

> Make a game where a warehouse robot sorts crates. Every weighing drains its battery, so let me pick the sorting algorithm that suits each truck.

A request like this became **Big-O Warehouse**. To play it, install the dependencies and run `node harness/cli/ga.mjs serve games/sorter` from the repository root.

| Step | What happens |
| --- | --- |
| 1. Say what to learn | The assistant asks one round of questions to pin down what the player does, the art style and the languages. |
| 2. Play and revise | You play the first two minutes, then a full run. The assistant revises with your feedback over two or three rounds. |
| 3. Check and submit | `ga verify` checks that the game runs, that newcomers understand it and that the rules are right. Then submit it to GameHub. |


The full nine steps and the six checks


| # | What you do |
| --- | --- |
| 1 | **Clarify.** Answer one round of questions about the core action, original setting, template, look, devices and languages. Your words go in `requirements.json`. The deciding rules and their sources go in `design/knowledge.json`. Run `ga spec-check my-game --lint`. |
| 2 | **Approve the style.** Before building, see a mock-up of the game screen in its art style on every supported device and in every shipped language. Use `ga checkpoint my-game style` to show it and record your verdict. |
| 3 | **Start from a template.** Use `ga init my-game --adopt --id my-game --title "My Game" --template room-management`. Keep the controls and restart. Replace the setting, rules and endings. |
| 4 | **Play the first two minutes.** Use `ga checkpoint my-game greybox`. Have someone play and see whether they find the goal and first action on their own. |
| 5 | **Finish a playable slice.** Build a beginning, middle and ending with the art in place and a reason to play again. Open the build with `ga serve my-game`. |
| 6 | **Revise with people.** Play two or three revisions. Keep the feedback, requirement IDs and fixes together. Use `ga build-id my-game` to identify the build people played. |
| 7 | **Verify.** Run `ga verify my-game` and review the evidence. |
| 8 | **Pack.** Run `ga pack my-game` to make store media. |
| 9 | **Publish.** Run `ga publish my-game` to register a verified game for the catalogue. Submission requirements |

#### The Six Checks

`ga verify` runs one flow. It takes locales, platforms and orientation from the game's declaration. Rule fidelity and agent support are on by default. Set `claims.knowledge` or `claims.agents` to `false` in `ga.json` to opt out of the corresponding checks.

| Check | What it looks at |
| --- | --- |
| Opens and plays | Launch, rendering, input, restart, the core loop, shipped languages and input feedback (`feel`). |
| A newcomer knows what to do | Onboarding, readable copy, first-look answers, blind play, interface layout (`ux`) and cues with text hidden (`notext`). |
| Looks good in the chosen style | Assets, animation, art checks, use of the play area (`world`) and motion or cast response (`life`). |
| Fun and fair | Outcome spread, difficulty, blind play, shortcuts that dominate (`dominance`) and whether play exercises declared rules or content (`coverage`). |
| The domain's rules decide outcomes | Rule sources and whether removing a deciding rule changes an outcome (`groundTruth`). |
| Replays reliably and agents can train | Seeded repeat runs, the environment API and improvement over a frozen baseline on held-out tasks (`mastery`). |

Run `ga verify my-game --details` for the individual results, including the separate requirements check. The optional `ga verify my-game --profile portfolio` adds the production record (`production`), catalogue comparisons and art evidence. The catalogue requires both claims and both English and Simplified Chinese. Verification contract


## Quick Start

### Install from Source

Use Node.js 20.10 or later.

```sh
git clone https://github.com/HKUDS/Game-Anything.git game-anything
cd game-anything
npm install
node harness/cli/ga.mjs --help
```

From this checkout, substitute `node harness/cli/ga.mjs` for `ga` to use the CLI directly.

### Install into Your Coding Workspace

From the checkout root, open the block for your tool and run it. To reuse a workspace, set `workspace` to its path in place of `$(mktemp -d)`.


Codex

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --codex
cd "$workspace"
```


Claude Code

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --claude
cd "$workspace"
```


WorkBuddy

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --workbuddy
cd "$workspace"
```


Gemini CLI

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --gemini
cd "$workspace"
```


Cursor

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --cursor
cd "$workspace"
```


OpenCode

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --opencode
cd "$workspace"
```


GitHub Copilot

```sh
workspace=$(mktemp -d)
bash scripts/install.sh "$workspace" --copilot
cd "$workspace"
```


Open the workspace in your tool and say “Use `ga-start` to make a game about …”. In `OpenCode`, start the prompt with `/game-anything`. The installer puts `ga` and the skills in the workspace. The rest of this README uses `ga` as shorthand for `npx --no-install ga` there. Host setup

For automated browser checks, run `npx --no-install playwright install chromium` in the workspace.

### Play Your First Build

1. In the installed workspace, make a bakery shift from the room-management template.

   ```sh
   npx --no-install ga init first-game \
     --id first-game --title "First Game" \
     --template room-management
   ```

2. Start the preview.

   ```sh
   npx --no-install ga serve first-game
   ```

3. Open the address it prints. Follow the tickets through the workstations and finish the shift. Add `?lang=en` or `?lang=zh-CN` to switch languages.

## What's Inside

Game-Anything is a harness for AI coding tools. It has five layers.

| Layer | What it does |
| --- | --- |
| Skills | The studio handbook. Start with `game-anything` or ga-start. The skills cover design, narrative, art, animation, audio, interface, accessibility, localisation, build, domain rules, agent environments, playtesting and release. |
| `ga` CLI | Create, check and package games, run agent environments and register releases. |
| Kits | Choose a look and a template, then declare the game’s contract.Styles · Genre templates · Engine templates · Schemas |
| Agent API | Use the JavaScript client or `Python` client. The baselines include random, greedy, Q-learning and PPO policies. |
| GameHub | Play, share and submit games. |

| Task | Start here |
| --- | --- |
| Make a game from your own rules or source | Install the `ga-start` skill and describe the game. Quick start |
| Try a template or choose a look | `ga init` or `ga styles --serve` |
| Preview and check a build | `ga serve` and `ga verify` |
| Run the game as an agent environment | `ga env` and `ga arena`. Agent training |
| Play or submit a game | GameHub · Submission guide |

## CLI Reference

| Command | What you get |
| --- | --- |
| `ga init ` | A game scaffold with the chosen template, style and manifest. Supply `--id` and `--title`. |
| `ga styles --serve` | A local preview of style packs you can play. |
| `ga serve ` | An address to open in a browser. |
| `ga checkpoint  style\|greybox` | A review page for the style or the first two minutes. |
| `ga verify ` | Six checks and a report at `qa/verification.json`. |
| `ga pack ` | Store covers and, with `--gif`, a gameplay clip. |
| `ga publish ` | A registry entry when the game's release checks pass. |
| `ga hub --root .` | A local GameHub catalogue. |


Agent, review and maintenance commands

Run `ga help --all` for arguments and diagnostic options.

| Area | Commands |
| --- | --- |
| Agent environments | `ga env`, `ga arena`, `ga window`, `ga runcard`, `ga wrap`, `ga evolve` |
| Play and review | `ga validate`, `ga playtest`, `ga playtest-summary`, `ga session`, `ga blind-pack`, `ga blind-import`, `ga spec-check`, `ga build-id`, `ga record`, `ga shots`, `ga judge`, `ga judge calibrate` |
| Build and art | `ga edit`, `ga content check`, `ga style refresh`, `ga art-check`, `ga art-shots`, `ga art-board`, `ga assets lines`, `ga assets fetch`, `ga assets import`, `ga assets check`, `ga assets gen`, `ga team` |
| Catalogue and setup | `ga showcase`, `ga registry check`, `ga doctor`, `ga where` |


## AI Practice

The same game is a practice ground for AI agents. An agent here is a trained program, not the assistant that built the game. People click in the browser. Agents play through an API under the same rules, game after game, and earn rewards the rules define. Test an agent on levels it never saw in training, and its win rate shows how much it has learned.


This is one example. In the market example game (a small training example in the repository, not one of the 16 launch games), the simplest tabular Q-learning agent wins none of 64 unseen levels after 3 practice games, and 89% after 1536. Random play stays at 3%. Each point is trained 5 times, and the shading spans the lowest to highest of the 5. Reproduce it

All 16 launch games offer the same training API, described in the next section.

## Agent Training

The game declares observations, actions, difficulty and seed splits in `ga.json`. The same simulation runs for browser play and headless training. `reset` starts a seeded task. `step` applies a legal action and returns an observation, a reward and whether the episode ended or was cut short. Tasks with declared splits use a rules-based terminal verifier. Each of the 16 launch games includes a headless environment. Game and environment contract

| Command | What you get |
| --- | --- |
| `ga env ` | A session over JSON Lines, or loopback HTTP with `--http `. |
| `ga arena ` | Results from policy runs on fixed and held-out tasks. |
| `ga window ` | The difficulty tiers where a policy wins 20–80% of its runs. |
| `ga runcard ` | A run card with the capability, tasks and benchmark results. |


Run one step from Python

With Python 3.10 or later, run this in the installed workspace that contains `first-game`. Stop the preview server with Ctrl+C first if it is still running in that terminal.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install ./node_modules/game-anything/harness/agent-api/python
```

Run the following with `.venv/bin/python`. It resets a training task, samples from the legal-action mask and takes one step.

```python
from ga_env import GymEnv
with GymEnv(command=["npx", "--no-install", "ga", "env", "first-game"]) as env:
    obs, info = env.reset(seed=100001, options={"split": "train"})
    action = env.action_space.sample(mask=info["action_mask"])
    obs, reward, terminated, truncated, info = env.step(action)
```

Training and evaluation guide · Baseline policies


## Ecosystem and Integrations

| Area | Where to go |
| --- | --- |
| Coding workspaces | Workspace instructions, skill links and native manifest configuration. Host adapters |
| Browser engines | Engine templates and separate web export routes. Web export contract |
| Agent runners | Client and runner setup for an external training host. Environment integration |
| Catalogue hosting | Build the gallery, deploy isolated games and configure optional embedding and counters. GameHub deployment |
| Harness evaluation | Studies and reproducible evaluations of the harness itself. Evaluation tree |


Repository layout

| Path | What you'll find |
| --- | --- |
| `harness/` | The handbook, CLI, game-making kits and agent API. |
| `gamehub/` | The browser catalogue, build tools and submission integration. |
| `games/` | The launch games. |
| `integrations/` | Workspace adapters and the shared source for plugin manifests. |
| `eval/` | Evaluation studies and benchmarks. |
| `assets/readme/` | Images used in the repository READMEs. |
| `scripts/` | Installation and release commands. |


## What You Can Learn

The 16 launch games cover 10 fields. Most teach knowledge you can use: dosing, triage, signal timing, limiting reagents, when to raise rates.


FieldGameWhat you learn
AI and Computer Science (1)Big-O WarehouseSorting and search: comparison counts, best and worst cases, the n log n lower bound, counting sort, binary search
Transport and Urban Planning (1)Green WaveSignal timing: minimum-delay cycle length, saturation flow, green split, offsets, queue length
Physics and Engineering (4)Truss Me!Planar truss statics: method of joints, cables in tension only, Euler buckling
Light the TownVoltage and current, series and parallel circuits, conservation laws, fuse sizing
Space CourierOrbital mechanics
Glide HomeThermal soaring and speed to fly
Life Science and Medicine (4)Ten WintersLotka–Volterra predator–prey model, the 10% trophic rule, carrying capacity
What Will BloomMendelian inheritance, independent assortment, incomplete dominance, test crosses, linkage and recombination
Auntie Chen's PillsPharmacokinetics: half-life, accumulation and steady state, loading doses, renal dose adjustment
Who's NextFive-level emergency triage (algorithm version 5, adults)
Chemistry and Materials Science (1)Not One AtomStoichiometry: balancing equations, limiting reagents, yield
Earth Science and Environmental Studies (1)Tomorrow's SkyMeteorology: fronts, pressure tendency, cloud genera, wind shifts, radiation fog
Social Science and Psychology (1)Objection!US Federal Rules of Evidence
Language and Linguistics (1)Piece by PieceChinese character structure: semantic and phonetic components; pictographs, ideographs and phono-semantic compounds (2013 Table of General Standard Chinese Characters)
Design and Arts (1)Street BandFunctional harmony: chord tones, tonic–predominant–dominant flow, independent outer voices, resolving tendency tones, cadences
Business and Economics (1)Twelve Months at the BankMonetary policy: interest-rate rules, the expectations-augmented Phillips curve, policy lags, forward guidance


See all 16 games

| Cover | Game and domain |
| --- | --- |
| [][play-bridge] | **Truss Me!** · [Play][play-bridge]*Truss statics* · Brace the span and pick members that can carry a truck. |
| [][play-circuits] | **Light the Town** · [Play][play-circuits]*Electric circuits* · Wire the shops and keep the fuses intact at peak demand. |
| [][play-ecology] | **Ten Winters** · [Play][play-ecology]*Population ecology* · Time wolf releases, deer culls and habitat work across ten winters. |
| [][play-genetics] | **What Will Bloom** · [Play][play-genetics]*Plant inheritance* · Choose which plants to cross to grow the flower a customer ordered. |
| [][play-glider] | **Glide Home** · [Play][play-glider]*Cross-country soaring* · Climb in rising air and choose your speed to get home by sunset. |
| [][play-hanzi] | **Piece by Piece** · [Play][play-hanzi]*Chinese character structure* · Use meaning and sound components to finish the shop signs. |
| [][play-harmony] | **Street Band** · [Play][play-harmony]*Functional harmony* · Pick chords for the melody and land them on the beat. |
| [][play-monetary] | **Twelve Months at the Bank** · [Play][play-monetary]*Monetary policy* · Set rates over twelve meetings and steady prices without a recession. |
| [][play-objection] | **Objection!** · [Play][play-objection]*Courtroom evidence* · Hear the question, find the grounds and object before the answer. |
| [][play-orbit] | **Space Courier** · [Play][play-orbit]*Orbital mechanics* · Time burns to deliver cargo between stations on one tank of fuel. |
| [][play-pharma] | **Auntie Chen's Pills** · [Play][play-pharma]*Pharmacokinetics* · Time each dose so drug levels stay within range. |
| [][play-reaction] | **Not One Atom** · [Play][play-reaction]*Reaction stoichiometry* · Balance the recipe and pour just enough to fill the order. |
| [][play-sorter] | **Big-O Warehouse** · [Play][play-sorter]*Sorting and search* · Pick the right method to sort the cargo before the robot runs out of power. |
| [][play-traffic] | **Green Wave** · [Play][play-traffic]*Traffic signal timing* · Time the green lights so morning queues clear. |
| [][play-triage] | **Who's Next** · [Play][play-triage]*Emergency triage* · Read the signs and decide which patient should be seen first. |
| [][play-weather] | **Tomorrow's Sky** · [Play][play-weather]*Weather forecasting* · Read clouds, wind and pressure, then raise tomorrow’s forecast flag. |


## Roadmap

- **Games for AI, coding and data science.** Today Big-O Warehouse is the only game on computing. Next: machine learning (overfitting, the learning rate in gradient descent), data science (A/B test significance, sampling bias) and more programming topics.
- **A more professional production pipeline.** Game making that works like a real studio: clearer roles for design, art, audio, QA and production, each with its own hand-offs and reviews.
- **More domains, more games for people and agents.** Turn more bodies of knowledge into games that people enjoy playing and agents can train on, from our team and from community submissions. Today’s games lean towards science, engineering and medicine (12 of 16). Not yet covered: history, geography, literature, philosophy and mathematics itself (probability, geometry).

## Acknowledgements

Here are the tools, components and sources credited in the project. See Third-party notices for licence texts and credits for bundled components.

**Other excellent game-making harness projects:** Claude-Code-Game-Studios · awesome-gamedev-agent-skills · novel-to-game · godogen · OpenGame


Tools and hosts

Codex · Claude Code · WorkBuddy · CodeBuddy · Gemini CLI · Cursor · OpenCode · GitHub Copilot · Blender · Node.js · npm · npx · Python · Gitleaks · Docker · GitHub · GitHub Actions · Playwright · Chromium · Chrome · Firefox · WebKit · Safari · FFmpeg · Sharp · Pillow · NumPy · glTF Transform


Runtimes and engines

Phaser · Three.js · Godot · Unity · Tone.js · Ink · inkjs · Gymnasium · PettingZoo · CleanRL · PyTorch · Verifiers · ICU · CLDR · Unicode


Asset sources and licences

Kenney · Interface Sounds · KayKit · Quaternius · Poly Haven · Pixel Frog · Game-icons.net · SubspaceAudio · Project Utopia · SketchyLogic · itch.io · Creative Commons · MIT · SIL Open Font License · Microsoft · IBM Corp · Mapbox · Three.js Authors · Richard Davey · Arnout Kazemier · Vladimir Agafonkin · Don McCurdy · Christoph Guttandin · Yotam Mann · inkle Ltd · inkjs contributors · Stefan Gustavson and Ian McEwan · The Anton Project Authors · The Atkinson Hyperlegible Next Project Authors · The Barlow Project Authors · The Cormorant Project Authors · The Fraunces Project Authors · The Instrument Serif Project Authors · The Outfit Project Authors · The Silkscreen Project Authors


Knowledge sources and standards

| Source | Used for |
| --- | --- |
| Federal Rules of Evidence; Cornell LII; United States Courts; UNCITRAL | Courtroom evidence rules and statute text |
| Emergency Severity Index Handbook (ENA); American Red Cross | Emergency triage levels and assessment |
| OpenStax Biology 2e; Mendel | Population dynamics and inheritance |
| OpenStax Chemistry 2e; IUPAC; CIAAW Standard Atomic Weights | Stoichiometry and atomic masses |
| University Physics; Ohm; Kirchhoff | Electric circuits |
| Baker & Haynes, Engineering Statics | Truss forces and equilibrium |
| Katzung, Basic & Clinical Pharmacology; FDA; PubMed; StatPearls | Pharmacokinetics and clinical sources |
| NASA (Glenn, NSSDCA, JPL Basics of Space Flight); ESA; Kepler; Hohmann | Orbital mechanics and transfers |
| Federal Reserve; European Central Bank; John B. Taylor; Milton Friedman; American Economic Review | Monetary policy rules and transmission |
| FAA Glider Flying Handbook; MacCready | Soaring and speed to fly |
| FHWA Traffic Signal Timing Manual; Webster | Signal timing and queues |
| WMO International Cloud Atlas; NOAA National Weather Service; Met Office; UCAR | Clouds, fronts and forecasting |
| EPA; USGS; Biological Conservation; National Geographic Society; FAO; USDA | Ecology, terrain and agriculture |
| Cormen et al., Introduction to Algorithms; Knuth, The Art of Computer Programming; GS1 | Sorting, search and item identity |
| Shuowen Jiezi; Table of General Standard Chinese Characters; CHISE IDS; cjkvi-ids; Wikisource | Chinese character structure and glyph data |
| Open Music Theory | Functional harmony and meter |
| LibreTexts; VIVA Pressbooks; Macmillan; W. H. Freeman; NGSS | Open textbooks and science standards |
| NFPA; ISO; ITU-R BS.1770-5 and BS.2434; GANG IESD; Sony ASWG-R001 | Safety standards and audio loudness |
| MDN; W3C WCAG; Apple HIG; Game Accessibility Guidelines; Xbox Accessibility Guidelines | Browser APIs and accessibility |
| Netflix Timed Text Style Guide; Fitts; Hick; Nielsen Norman Group; Journal of Memory and Language; CHI PLAY | Captions, interface timing and player research |
| Ron Gilbert; Emily Short; Daniel Cook; Raph Koster; Ian Schreiber; Keith Burgun; Side | Puzzle dependencies, narrative structure, skill atoms, balance, randomness and voice production |
| Clint Hocking; Don Carson; Henry Jenkins; The Art of Failure (MIT Press); ScreenSkills; V&A | Narrative, worldbuilding and production roles |
| Oklab; Color and Light; Figure Drawing for All It's Worth; Framed Ink; How to Render; The Illusion of Life; SIGGRAPH | Colour, drawing, composition and animation |
| The Art of Screenshake (Jan Willem Nijman); Juice It or Lose It (Martin Jonasson, Petri Purho); Math for Game Programmers (GDC); Robert Penner | Game feel, camera feedback and easing |
| Chris Wilson; Winifred Phillips | Audio scheduling and layered music |
| King Arthur Baking; Royal Mail; UPS; Lufthansa | Published service policies behind specific decisions |


Services and integrations

AGX · Cloudflare · OpenAI · GPT Image · ImageGen · VideoGen · ElevenLabs · Tencent


## Contributing

Contributing covers changes to the harness and contributions to the game catalogue. Security reporting covers private vulnerability reports.

## Licence

The project uses the `MIT` License. Bundled components carry their own terms in the third-party notices.

[node-requirement]: package.json
[python-requirement]: harness/agent-api/python/pyproject.toml
[project-license]: LICENSE


[license-badge]: https://img.shields.io/badge/License-MIT-green
[node-badge]: https://img.shields.io/badge/Node.js-%3E%3D20.10.0-339933
[python-badge]: https://img.shields.io/badge/Python-%3E%3D3.10-3776ab
[ci-workflow]: https://github.com/HKUDS/Game-Anything/actions/workflows/test.yml
[gamehub]: https://agx.cool/#/gamehub
[play-bridge]: https://bridge.gameanything.cc/game/index.html?lang=en
[play-circuits]: https://circuits.gameanything.cc/game/index.html?lang=en
[play-ecology]: https://ecology.gameanything.cc/game/index.html?lang=en
[play-genetics]: https://genetics.gameanything.cc/game/index.html?lang=en
[play-glider]: https://glider.gameanything.cc/game/index.html?lang=en
[play-hanzi]: https://hanzi.gameanything.cc/game/index.html?lang=en
[play-harmony]: https://harmony.gameanything.cc/game/index.html?lang=en
[play-monetary]: https://monetary.gameanything.cc/game/index.html?lang=en
[play-objection]: https://objection.gameanything.cc/game/index.html?lang=en
[play-orbit]: https://orbit.gameanything.cc/game/index.html?lang=en
[play-pharma]: https://pharma.gameanything.cc/game/index.html?lang=en
[play-reaction]: https://reaction.gameanything.cc/game/index.html?lang=en
[play-sorter]: https://sorter.gameanything.cc/game/index.html?lang=en
[play-traffic]: https://traffic.gameanything.cc/game/index.html?lang=en
[play-triage]: https://triage.gameanything.cc/game/index.html?lang=en
[play-weather]: https://weather.gameanything.cc/game/index.html?lang=en
