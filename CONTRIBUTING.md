# Contributing

Thanks for taking a look. This is a small prototype maintained by one person,
so the process is deliberately light.

## Setup

Requires Node.js 22 (the version the checks below were run with) and npm.

```bash
npm ci
npm run dev      # http://localhost:5180
```

The AI builder and voice input are optional. They need server-side provider
keys in an untracked `.env.local`; the variable names are documented at the
top of `server/aiProviders.ts`. Never commit keys or `.env*` files (they are
git-ignored). Without keys the game uses its on-device interpreter.

## Checks before a pull request

```bash
npm run build            # tsc --noEmit + vite build
npm run test:plan
npm run test:ai
npm run test:interior
npm run test:walk
npm run test:realworld
npm run test:explorer
npm run test:a11y
```

CI runs the same commands on every push and pull request. Please also:

- keep the architecture rules in the README (state changes go through
  `GameActions`, game content is JSON under `src/data/`, `src/visual/` is
  presentation only);
- add or extend a `scripts/test-*.mjs` section when you change gameplay logic;
- record the source and licence of any new third-party asset next to the file
  and in `docs/`.

## AI-assisted development

Parts of this project are developed with Claude Code. AI-assisted commits carry
a `Co-Authored-By: Claude` trailer, and all changes are reviewed by the
maintainer before they are merged. If you use an AI assistant for a
contribution, say so in the pull request and make sure you have read, run and
understood the change yourself.
