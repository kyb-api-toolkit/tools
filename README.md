# Row & Formula tools

Small free tools that run in your browser. Each one is a single static page: no sign-up, nothing is sent to a server, no build step. The pages carry one ad banner.

Live hub: https://kyb-api-toolkit.github.io/tools/

| Tool | What it does |
| --- | --- |
| [LLM token and API cost calculator](https://kyb-api-toolkit.github.io/tools/ai-token-cost-calculator/) | Estimate token counts and API cost across models. Prices are dated on the page. |
| [GGUF quant VRAM calculator](https://kyb-api-toolkit.github.io/tools/quant-vram-calculator/) | Check whether a model at a given quant fits your GPU memory. |
| [JSON formatter and validator](https://kyb-api-toolkit.github.io/tools/json-formatter/) | Format, minify, and find the exact spot where JSON breaks. |
| [Cut list calculator](https://kyb-api-toolkit.github.io/tools/cut-list/) | Plan board cuts for shelves and a workbench. |
| [Attempt odds calculator](https://kyb-api-toolkit.github.io/tools/attempt-odds/) | Chance of at least one success in N tries. |
| [Tournament points calculator](https://kyb-api-toolkit.github.io/tools/fortnite-points/) | Placement and elimination scoring. |
| [Stratagem loadout builder](https://kyb-api-toolkit.github.io/tools/stratagem-loadout/) | Save and share a Helldivers loadout with its codes. |

## Layout

- `index.html` is the hub.
- `<slug>/index.html` is one tool.
- `tools_ledger.json` tracks every tool: slug, live URL, source idea, build date.
- `sitemap.xml` and `robots.txt` are for search engines.

Hosted with GitHub Pages from `main`.
