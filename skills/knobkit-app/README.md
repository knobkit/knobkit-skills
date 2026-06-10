# knobkit-app

Build a runnable knobkit app fast: scaffold the project, choose the mount (browser) vs serve (Node)
tier, author a complete `demo.tsx` with the correct authoring API, then run it.

## Usage

Trigger it by describing the app you want:

- "Build me a knobkit app: a chatbot using a local browser model"
- "Make a knobkit app where I upload an image and a server-side model captions it"
- "Quick knobkit app: enter a number, show its square"
- "Scaffold a knobkit speech-to-text demo"
- "Add a knobkit UI for a form that plots a chart"

It fires even when "knobkit" isn't named, as long as the request describes an interactive
widget + event app.

## What it does

Walks from intent to a working app:

1. **understand** — pins down the interaction, inputs/outputs, and where the work runs (asking only
   what can't be inferred).
2. **choose_tier** — picks `mount` (browser, WebGPU, ships static) vs `serve` (stateless Node, for
   secrets / large models / native deps). It's the only line that changes between the two.
3. **scaffold** — copies the nearest reference project as the starting point (or `npm create
   knobkit@latest`), or locates the entry file in an existing project.
4. **author** — adapts the chosen reference project's `demo.tsx` to the user's app: declare widgets →
   `knobkit({...})` → `on(event, handler)` → `mount`/`serve`, with async reads, structured-edit
   writes, and `busy`/drop-guards where apt.
5. **run** — installs, typechecks, and tells the user how to run it.
6. **offer_playground** — optionally launches `knobkit playground`, a split-pane editor + live preview
   for fast, interactive refinement (offered, not forced; falls back to `knobkit dev`).

## Features

- **Correct authoring API.** Uses only real widget factories, events, and methods. Value inputs
  (`text`, `number`, `dropdown`, `upload`, …) emit `changed` with the value as payload — the skill
  bakes this in so handlers don't reach for events that don't exist.
- **Right tier, right final call.** Justifies mount vs serve and ends the entry in the matching
  `mount("#root")` / `serve()` — including the required `#root` selector.
- **Real, validated reference projects.** Six complete knobkit apps ship with the skill
  (`references/projects/`), each typecheck-validated against the published knobkit by `verify.mjs` —
  so they can't drift into fiction the way markdown snippets do. The agent copies the nearest one as a
  scaffold and adapts it, rather than synthesizing from memory.
- **Idiomatic state model.** Async reads, structured setters, `setup()` for once-per-session startup,
  and `busy()` for transient working spans (e.g. chat generation). Knows the current options —
  `chat({ markdown })`, `code({ wrap })` + `code.setLanguage()`, and `knobkit({ fill })` for full-bleed
  layouts.
- **Live REPL on request.** Offers `knobkit playground` (knobkit ≥ 0.0.6) — editor on the left, running
  app on the right, a file picker across the project's source, edits round-tripping to disk — on either
  tier. For a tight tweak → see → refine loop. Optional; falls back to `knobkit dev`.
- **Grounded, not guessed.** Points at `node_modules/knobkit/src/lib/widgets/<name>.ts` (the package
  ships its source) and the repo's `examples/*` as the source of truth for any uncertain signature.

## References

- `references/api.md` — the public authoring surface: `knobkit()`, the widget catalog, layout helpers,
  read/write/produce methods, and `setup`/`busy`/`enable`.
- `references/projects/` — six real, typecheck-validated knobkit apps the agent reads and adapts:
  `hello-mount`, `chat-local`, `caption-serve`, `form-table-chart`, `live-meeting`, `webcam-live`.
- `references/verify.mjs` — `node verify.mjs` installs each project and typechecks it against the
  published knobkit, so the references stay honest (run in CI).

## Eval results

Graded with-skill vs. a baseline that had full access to the knobkit repo (including `examples/`),
across three test apps (browser chatbot, server image-caption, simple square), 5 criteria each.

- **Skill: 15/15 criteria won. Baseline: 10 won, 2 tied, 3 lost.** The skill never lost to baseline.

**Where the skill adds value:** the no-example cases. On the simple app the baseline produced a
**broken `app.mount()`** (the selector is required) and a non-portable `workspace:*` dependency; on
the server app it used a fragile `file:../../../...` path. The skill got the tier call, the API, and a
portable scaffold right every time.

**Where the baseline holds up:** model-heavy apps (chatbot, captioner) where the repo's `examples/*`
are close templates to copy — both produced solid, idiomatic apps and tied.
