# Local Peer

> 一个离线的、垂直的个人助手：资料按你的行业长，性格按你的习惯长。

**Local Peer** is an offline-first, vertical personal assistant. It is not a general chatbot. It is meant to become the one working peer you actually want to open every day: someone who knows *your* domain's material, and who talks in a way that fits *you*.

Everything runs on the device you own. No account, no telemetry, no cloud dependency for the default path.

**Status:** design / specification stage — building, not launched. This repository currently holds the idea, the design, the profile format, the knowledge layout, and the engineering notes. The runtime is being assembled against a local 4B GGUF model by a solo indie developer who is learning as they go.

---

## Why this exists

Most tools split cleanly onto two shelves: work tools that are accurate, auditable and joyless, and companion / character tools that are warm, immersive and useless for real work. The assumption behind that split is that being easy to be around and being professionally useful pull in opposite directions.

This project starts from the opposite bet. Work is usually the part people have to push themselves through; the things we like are the things we come back to without being asked. If the assistant you genuinely enjoy talking to is also the one that knows your domain's material — the specs, the budget versions, the review notes — then the friction of opening the work at all goes down. **Personality fit here is not decoration on top of a productivity tool; it is the thing that makes the professional layer get used.**

So Local Peer is deliberately both: a vertical, offline professional assistant with a real knowledge layer, and a working peer whose register fits the one person using it. Same model, same short clean replies, two layers that do not get in each other's way.

Generic assistants are broad and bland; character bots are vivid and useless. This is the middle thing.

---

## The two things it gets right

### 1. Professional depth, added however you work

Most "personal assistants" are shallow because you cannot get your real material into them. Local Peer treats the knowledge layer as a first-class part of the design, with several ingestion paths instead of one upload button:

- drop a folder of Markdown / text notes into `knowledge/<domain>/`
- import documents (PDF, DOCX, XLSX, CSV) as local snapshots
- save a link as a local snapshot so the source never becomes a live dependency
- write quick entries by hand (a decision, a number, a client preference)
- mount an existing local index instead of rebuilding one

Retrieval is local and on-demand. Only the relevant pieces are injected into a turn, so the prompt stays short and the model stays fast. See [docs/ADDING-KNOWLEDGE.md](docs/ADDING-KNOWLEDGE.md).

Domains are explicit and separated. A design library (specs, brand rules, review notes, asset conventions) and a finance library (budgets, cost centers, reconciliation rules, reporting templates) do not get flattened into one soup.

### 2. Personality fit, not a costume

"Give the assistant a personality" usually means writing a paragraph of fiction and hoping for the best. Local Peer treats fit as a **configuration problem**:

- a small set of explicit dimensions (verbosity, warmth, directness, initiative, formality, pushback)
- one worked example exchange as the calibration anchor
- output constraints as hard system-level rules, kept separate from the description
- a short first message that sets the register without narrating a scene

The target is a *working peer in your own industry* — someone who understands what a late revision, a budget cut, or a client review actually means, and who does not perform enthusiasm at you. Templates live in [profiles/](profiles/).

A few hard-won rules are documented in [docs/NOTES.md](docs/NOTES.md): small models imitate examples rather than obey prohibitions, so the prompt has to be "sterile" — no narrative prose anywhere in the description, scenario, greetings, or examples.

---

## How it is meant to run

| Layer | Choice |
|---|---|
| Model | local 4B GGUF, non-thinking / instruct branch, Q4_K_M |
| Knowledge | local files + local index, no remote store |
| Persona | plain-text profile, versioned alongside the material |
| Interface | a chat window with the model loaded from disk, no service to configure |
| Network | default path fully offline; nothing leaves the device |

An **OpenAI-compatible key is optional** and only used as a comparison / overflow path: to A/B hosted open models against the local baseline, or when a job genuinely does not fit on the device. The local path stays the default. Prompts are never stored or used for training. This is also why the project is being evaluated against Boost-style hosted open models — the point is to measure what a local 4B already does well, not to move the assistant into the cloud.

---

## Repository layout

```
README.md                      this page
LICENSE                        MIT
docs/DESIGN.md                 the two layers, the starting bet, and the decisions behind them
docs/ADDING-KNOWLEDGE.md       ingestion paths, directory rules, injection policy
docs/NOTES.md                  engineering notes from early experiments
profiles/*.example.md          two worked profiles (design, finance)
knowledge/<domain>/            your own material, kept local (not committed)
```

---

## Start here

1. Read [docs/DESIGN.md](docs/DESIGN.md) for the shape of the thing.
2. Copy a profile from [profiles/](profiles/) and adjust the dimensions to your own working style.
3. Put a handful of real notes under `knowledge/<domain>/`.
4. Open a fresh session with the local model loaded and try a short, ordinary question — the first message and one example exchange are enough to tell you whether the register fits.

---

## Roadmap

- [x] Profile format and output constraints
- [x] Knowledge directory convention and injection policy
- [x] Design notes on prompt length, caching and small-model behavior
- [ ] Local index builder for the ingestion paths
- [ ] Profile calibration helper (a few questions → dimension values)
- [ ] On-device speech in / out, with clean dialogue only
- [ ] Packaged client that loads a GGUF file directly, without a separate runtime

---

## License

MIT. See [LICENSE](LICENSE).

## Privacy

The default path is offline. No account, no analytics, no prompt storage. If you ever connect an external provider, that provider's policy applies to what you send it — the design keeps such connections optional and explicit. Your own material under `knowledge/` is never committed to this repository (see `.gitignore`).
