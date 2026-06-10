# knobkit-skills

Claude Code skills for building [knobkit](https://github.com/knobkit/knobkit) apps — widget + event
web apps that run entirely in the browser or on a stateless Node server.

## Skills

- **[knobkit-app](./skills/knobkit-app)** — build a runnable knobkit app fast: scaffold the project,
  choose the mount (browser) vs serve (Node) tier, author a complete `demo.tsx` with the correct
  authoring API, then run it.

## Install

This repo is a Claude Code plugin marketplace. Add it, then install the skill:

```
/plugin marketplace add <owner>/knobkit-skills
/plugin install knobkit-app@knobkit-skills
```

(Or point `/plugin marketplace add` at a local clone of this repo.)

## Usage

Once installed, describe the app you want and the skill triggers:

- "Build me a knobkit app: a chatbot using a local browser model"
- "Make a knobkit app where I upload an image and a server-side model captions it"
- "Quick knobkit app: enter a number, show its square"

See [skills/knobkit-app/README.md](./skills/knobkit-app/README.md) for the full feature list and
eval results.
