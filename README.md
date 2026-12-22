<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" width="100%" alt="WOODWERD Design. WOODWERD Toolkit. Tools for makers who build, print and loop.">
</picture>

## WOODWERD Loop

A drawing review cycle with Claude. You mark up the set, Claude revises the drawings and answers under every markup, and you review the next revision.

**[Set up Loop](https://woodwerd.github.io/REDLINE/loop/)** · [Try Redline Ctrl, no account](https://woodwerd.github.io/REDLINE/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/loop-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="assets/loop-light.webp">
  <img src="assets/loop-light.webp" width="100%" alt="Loop open on a floor plan, one sheet of a 22-sheet set. Red markups on the plan: a cloud around the kitchen island, a hatched closet, a centerline through the courtyard and a dimension across the great room. The list on the right shows Claude's reply under the kitchen markup, with buttons to accept it or send it back.">
</picture>

<sub>The set is the Terlingua Concept, a WOODWERD design concept, not for construction.</sub>

| Step | Whose turn | What happens |
| --- | --- | --- |
| Mark up | You | Cloud the kitchen, run a centerline through the court, hatch a closet, or call out a note. |
| Submit | You | Your markups go to Claude. |
| Revise | Claude | Claude changes the drawings, answers under each markup and issues the next revision. |
| Review | You | Accept each answer or send it back with a note. Add new markups and go again. |

It repeats until every markup is closed, and the page always says whose turn it is. Loop runs inside your own Claude account. The same markup tools work on their own as Redline Ctrl, in your browser, with nothing uploaded.

| Tool | What it does | Status |
| --- | --- | --- |
| [WOODWERD Loop](https://woodwerd.github.io/REDLINE/loop/) | Redline Ctrl run inside your own Claude account as a review cycle: submit your markups, Claude replies under each one, then draws the next revision. [Source](https://github.com/WOODWERD/REDLINE/tree/main/loop) | Public beta |
| [Redline Ctrl](https://woodwerd.github.io/REDLINE/) | Mark up a PDF drawing set in your browser: clouds, callouts, measures and stamps for UI, product and architectural work. Download it or send it back; nothing is uploaded. [Source](https://github.com/WOODWERD/REDLINE) | Public beta |

## The rest of the kit

WOODWERD uses design to solve everyday problems. Loop is the newest part of a wider kit. Most of the rest is about control: hardware you build, digital tools that give it a job, and software that puts your other tools to work. Some of it is for everyday life, because a good tool can make a day better as well as more productive. Everything released here is open and free to use.

<img src="assets/families.png" width="100%" alt="Five pictures. Loop: a floor plan with red review markups, a cloud around the kitchen island and a dimension across the great room. Build: a printed case and display board, shown apart. Add: a touch screen running a dictation tool. Work with: the cut drawing for a printed label. Everyday life: a large, calm clock on a dark phone screen.">

## Build an interface

Start here. A small touch-screen board in a printed case makes a control you can put on your desk. Buy the [Cheap Yellow Display](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display), build the case, then decide what it becomes.

| Tool | What it does | Status |
| --- | --- | --- |
| [Ctrl Case](https://woodwerd.github.io/cyd-case/) | A printed housing for the 2.8" board, shared by every display tool. [Source](https://github.com/WOODWERD/cyd-case) | Released |

## Add a digital tool

Software gives the board its job. Load different firmware and the same board becomes a different tool.

| Tool | What it does | Status |
| --- | --- | --- |
| [ESP Ctrl](https://woodwerd.github.io/esp-ctrl/) | Flash firmware and watch the serial log in your browser. [Source](https://github.com/WOODWERD/esp-ctrl) | Stable |
| [Flow Ctrl](https://woodwerd.github.io/cyd-flow-ctrl/) | Dictation remote for Wispr Flow. [Source](https://github.com/WOODWERD/cyd-flow-ctrl) | Released |
| [Media Ctrl](https://woodwerd.github.io/cyd-media-ctrl/) | Media remote for iPad, iPhone, Mac and Windows. [Source](https://github.com/WOODWERD/cyd-media-ctrl) | Beta |
| [Claude Ctrl](https://woodwerd.github.io/cyd-claude-ctrl/) | Push-to-talk remote for Claude's voice input, for Mac and PC. Unofficial. [Source](https://github.com/WOODWERD/cyd-claude-ctrl) | Beta |

## Work with your other tools

Some jobs don't need a new screen, just more from a machine you already own. These tools need no board. Mostly that machine is a printer: a label printer for the things around your bench, and a 3D printer whose filament you can keep count of. One is a touch display beside your Mac. Plus a record of what's in each box and a set of tool icons the others share.

| Tool | What it does | Status |
| --- | --- | --- |
| [Cable Ctrl](https://woodwerd.github.io/cable-ctrl/) | Fold-over cable flags for the Liene PixCut S1. [Source](https://github.com/WOODWERD/cable-ctrl) | Public beta |
| [File Ctrl](https://woodwerd.github.io/file-ctrl/) | Drawer labels for file cabinets. [Source](https://github.com/WOODWERD/file-ctrl) | Public beta |
| [Box Ctrl](https://woodwerd.github.io/box-ctrl/) | Labels for tool boxes, sized to the box you own. [Source](https://github.com/WOODWERD/box-ctrl) | Public beta |
| [Bin Ctrl](https://woodwerd.github.io/bin-ctrl/) | Labels for small hardware bins. [Source](https://github.com/WOODWERD/bin-ctrl) | Public beta |
| [Tool Ctrl](https://woodwerd.github.io/tool-ctrl/) | Every tool box you own, and what's in it, ready for Box Ctrl labels. [Source](https://github.com/WOODWERD/tool-ctrl) | Public beta |
| [Stack Ctrl](https://woodwerd.github.io/stack-ctrl/) | Your Systainers from Tool Ctrl, drawn to scale and stacked. [Source](https://github.com/WOODWERD/stack-ctrl) | Public beta |
| [Photo Ctrl](https://woodwerd.github.io/photo-ctrl/) | Photos of your tool boxes, sent to your own private repo and read by your own Claude into Tool Ctrl. [Source](https://github.com/WOODWERD/photo-ctrl) | Public beta |
| [Filament Ctrl](https://woodwerd.github.io/filament-ctrl/) | Filament on your shelf and which spools are in your Bambu Lab printer, kept in your own private repo and fed by your own Claude. [Source](https://github.com/WOODWERD/filament-ctrl) | Public beta |
| [Icon Ctrl](https://woodwerd.github.io/icon-ctrl/) | Icons for tools and shop things, drawn to read on a label. The other tools use them. [Source](https://github.com/WOODWERD/icon-ctrl) | Public beta |
| [Corsair Ctrl](https://woodwerd.github.io/corsair-ctrl/) | A touch panel for the Corsair XENEON EDGE beside a Mac: Claude Code sessions, app switching, media, everyday keys and Wispr Flow voice. Mac only. [Source](https://github.com/WOODWERD/corsair-ctrl) | Beta |

## Tools for everyday life

Not everything here is about getting more done. These tools are made to live with, so the ordinary parts of a day go a little better. They need no board.

| Tool | What it does | Status |
| --- | --- | --- |
| [Next Ctrl](https://woodwerd.github.io/next-ctrl/) | What to work on next, today and tomorrow. Say it to Claude with /today or type it; your list stays in your own private repo. [Source](https://github.com/WOODWERD/next-ctrl) | Public beta |
| CtrlClock | A calm nightstand clock for iPhone that knows what tomorrow holds | In progress |

## Detour by Design

Everyday problems, solved by design. Follow along on [the WOODWERD channel](https://www.youtube.com/@WOODWERD).

## For builders

Every released tool here is MIT licensed, so take what's useful.

- **Tried it on something new?** Reports from other boards, Windows and Linux help most. Open an issue on that tool's repo and say what you used.
- **[ctrl-docs-theme](https://github.com/WOODWERD/ctrl-docs-theme)** is the documentation theme behind these guides, for Material for MkDocs.
- **[ESP32-Cheap-Yellow-Display](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display)** is the community home of the board. Start there to write your own firmware.

---

<a href="https://woodwerd.com#gh-light-mode-only"><img src="assets/mark-light.svg#gh-light-mode-only" height="34" alt="WOODWERD Design"></a><a href="https://woodwerd.com#gh-dark-mode-only"><img src="assets/mark-dark.svg#gh-dark-mode-only" height="34" alt="WOODWERD Design"></a>

<sub>THINK · DESIGN · STYLE</sub>

<sub>WOODWERD LLC, Austin, Texas. Residential design, device apps, open hardware. Same eye, different materials. Independent projects, not affiliated with or endorsed by Espressif, Wispr, Liene, Corsair or Anthropic.</sub>
