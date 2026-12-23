# pi-roam-plugins

Pi Roam plugins for [byteowlz](https://github.com/byteowlz) tools. Each plugin is its own folder, installed into Pi Roam as a
directory plugin source (or from a git checkout of this repository).

| Plugin | What it does |
| --- | --- |
| [`sldr/`](sldr/README.md) | Browse the [sldr](https://github.com/byteowlz/sldr) slide library and create, build and preview decks. |

## Install

In Pi Roam, add the plugin folder as a plugin source (for example `dir:~/byteowlz/pi-roam-plugins/sldr`), then apply the
rollout. The plugin runs on this device and calls the `sldr` CLI on the machine's `PATH` (or `$SLDR_BIN`).

## Develop

Each plugin folder has its own `package.json`:

```sh
cd sldr
npm install --ignore-scripts
npm run format
npm run check
npm test
npm run test:page
```

Plugins are plain TypeScript on the Pi Roam plugin API: a `contract.ts` (kinds, views, remote objects), a server facet, a
web facet and a worker facet for agent tools.
