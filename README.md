# site

Landing pages and documentation for CLI projects. Built with VitePress.

Published at **https://app.blahaj.uk/**

## Projects

| Project | Description |
|---------|-------------|
| [canvas-cli](https://github.com/thedavidweng/canvas-cli) | Canvas LMS CLI |
| [zenodo-cli](https://github.com/thedavidweng/zenodo-cli) | Zenodo/InvenioRDM CLI |
| [monarchmoney-cli](https://github.com/thedavidweng/monarchmoney-cli) | Monarch Money CLI |
| [flickr-cli](https://github.com/thedavidweng/flickr-cli) | Flickr CLI |
| [qualtrics-cli](https://github.com/thedavidweng/qualtrics-cli) | Qualtrics XM & Offline Survey Compiler CLI |
| [beli-cli](https://github.com/thedavidweng/beli-cli) | Beli CLI |
| [money](https://github.com/thedavidweng/money) | Personal finance backend — [docs on unified site](https://app.blahaj.uk/money/) (Astro landing at [thedavidweng.github.io/money](https://thedavidweng.github.io/money/) still active during migration) |

The hub also links to desktop apps with their own landing pages: [OpenKara](https://openkara.blahaj.uk/), [Sukiru](https://sukiru.blahaj.uk/), [Apple Say](https://apple-say.blahaj.uk/), [SDF Flash GUI](https://sdf-flash-gui.blahaj.uk/), [tg-drive](https://tg-drive.blahaj.uk/), [Vapourfly](https://vapourfly.blahaj.uk/), [OpenLoop](https://openloop.blahaj.uk/), and [Rainforest](https://rainforest.blahaj.uk/). [DeckPad](https://deckpad.blahaj.uk/) is a Decky Loader plugin that turns a Steam Deck into a Bluetooth controller. [ADP Shifts](https://adp-shifts.blahaj.uk/) is a browser extension that copies an ADP Workforce Now schedule into Google Calendar. The hub also lists Switch 2 projects that link to their GitHub repositories: [Warthog for Switch 2](https://github.com/thedavidweng/warthog-switch2), [KaiBench](https://github.com/thedavidweng/KaiBench), [wiliwili-plus](https://github.com/thedavidweng/wiliwili-plus), [KaiUpdater](https://github.com/thedavidweng/KaiUpdater), and [KaiLocale](https://github.com/thedavidweng/kailocale).

## Development

Requires [Bun](https://bun.com/) 1.4.4 and Node.js 24 for the development server and documentation sync.

```bash
bun install
bun run dev
```

## Sync documentation

Documentation is synced from each CLI repository's `docs/` directory (not hand-written). Re-run after upstream doc changes. tg-drive is not synced: its site is [thedavidweng.github.io/tg-drive](https://tg-drive.blahaj.uk/), and its guides stay in that repository.

```bash
# Clone or update CLI repos (example)
mkdir -p /tmp/cli-docs-sync
for repo in canvas-cli zenodo-cli monarchmoney-cli flickr-cli qualtrics-cli beli-cli money; do
  gh repo clone thedavidweng/$repo /tmp/cli-docs-sync/$repo -- --depth=1
done

bun run sync-docs --source=/tmp/cli-docs-sync
```

Or with a custom source path:

```bash
node scripts/sync-docs.mjs --source=/path/to/parent/containing/repos
```

## Build

```bash
bun run build:agent-files   # regenerate money llms.txt / agent.json
bun run build
bun run preview
```

## License

MIT
