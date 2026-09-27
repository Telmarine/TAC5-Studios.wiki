<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Title Scrolls</h1>
<p><strong>Find a scroll. Unlock a title. Wear it in chat.</strong></p>
<p>Title Scrolls adds a real, collectible player-title system built around loot instead of commands. Find a <strong>Title Scroll</strong> in a chest, right-click it to unlock the title tied to that specific scroll, then open the in-game GUI to see everything you've collected — and everything you haven't found yet.</p>
<p>No title list ships hardcoded. Every title is a small JSON file, so the mod fits whatever your server is about — fantasy ranks, meme titles, lore-driven achievements, whatever you want.</p>
<ul>
<li><strong>Loader:</strong> NeoForge</li>
<li><strong>Minecraft:</strong> 1.21.1</li>
<li><strong>Dependencies:</strong> None required. <a href="https://modrinth.com/mod/neoessentials">NeoEssentials</a> integration is automatic if present.</li>
<li><strong>License:</strong> <a href="https://claude.ai/cowork/LICENSE">Custom — free to use, credit required, no resale</a></li>
</ul>
<hr>
<h2>Table of contents</h2>
<ul>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#how-it-looks-in-game">How it looks in-game</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#how-it-works">How it works</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#writing-your-own-titles">Writing your own titles</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#loot-table-integration">Loot table integration</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#neoessentials-chat-integration">NeoEssentials chat integration</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#starter-title-pack">Starter title pack</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#features-at-a-glance">Features at a glance</a></li>
<li><a href="https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#license">License</a></li>
</ul>
<hr>
<h2>How it looks in-game</h2>
<p>The <code>/title</code> menu is a real inventory-style grid, not a text list or a command you have to memorize the arguments for:</p>
<ul>
<li>Every slot you've unlocked shows an icon with a border color for its rarity.</li>
<li>Anything you haven't found yet is a plain <code>?</code> — no name, no rarity hint, no spoilers.</li>
<li>Titles are grouped by rarity automatically, lowest to highest.</li>
<li>Click a collected title to make it your active one. It sticks across logins.</li>
</ul>

Rarity | Border color
-- | --
Common | Green
Rare | Blue
Epic | Purple
Legendary | Gold
Unique / S-Class | Red


<p>Fully independent per-pool rolls, so a single loot event can theoretically hit more than one tier at once — that's expected and just means an extra-lucky pull.</p>
<h2>NeoEssentials chat integration</h2>
<p>If <a href="https://modrinth.com/mod/neoessentials">NeoEssentials</a> is installed, Title Scrolls automatically registers an <code>{active_title}</code> chat placeholder — nothing to configure, it's detected at boot. Add it to NeoEssentials' own chat-format string and a player's active title shows up right in chat next to their existing rank:</p>
<pre><code class="language-json">"default": "&lt;{neoessentials_prefix}&amp;7[{active_title}&amp;7] {neoessentials_displayname} {neoessentials_suffix}&gt; {MESSAGE}"
</code></pre>
<p>produces something like:</p>
<pre><code>&lt;[Owner] [Kitsune] PlayerName&gt; hey everyone
</code></pre>
<p>NeoEssentials is <strong>entirely optional</strong>. Everything (unlocking, the GUI, persistence) works the same with or without it; you just lose the automatic chat-tag placeholder if it's absent.</p>
<h2>Starter title pack</h2>
<p>Not sure where to start writing your own titles? Grab the <strong>Starter Title Pack</strong> from the <a href="https://modrinth.com/mod/title-scrolls">Modrinth page</a> — a ready-to-use datapack with 34 example titles across all five rarity tiers, each with its own flavor text and (Epic and above) a hand-picked multi-color display name. Drop it in <code>world/datapacks/</code>, <code>/reload</code>, and you have a working title set on day one. Edit, delete, or replace any of it freely — it's just JSON.</p>
<h2>Features at a glance</h2>
<ul>
<li>One reusable item — no per-title item registration, ever.</li>
<li>Persistent per-player storage (survives logout/relogin) via NeoForge's Data Attachment API.</li>
<li>A real inventory-grid GUI grouped by rarity, not a chat menu or a command you have to already know the syntax for.</li>
<li>Undiscovered titles are a full mystery — no name, no rarity leak, nothing until you actually find them.</li>
<li>Duplicate-safe: an already-owned scroll isn't consumed, so it stays tradeable.</li>
<li>Zero titles hardcoded — completely data-driven via datapack JSON, hot-reloadable with <code>/reload</code>.</li>
<li>Optional, auto-detected NeoEssentials chat placeholder integration.</li>
<li>Works with any loot-table-driven mod (Lootr included) since granting a title is just a normal item + data component.</li>
</ul>
<h2>License</h2>
<p>Free to use and include in any modpack (paid or free), with credit to the original author, <strong>Telmarine</strong>. Not for resale or repackaging as a paid product on its own. Full terms in the <a href="https://claude.ai/cowork/LICENSE">LICENSE</a> file.</p></body></html><!--EndFragment-->
</body>
</html># Title Scrolls

**Find a scroll. Unlock a title. Wear it in chat.**

Title Scrolls adds a real, collectible player-title system built around loot instead of commands. Find a **Title Scroll** in a chest, right-click it to unlock the title tied to that specific scroll, then open the in-game GUI to see everything you've collected — and everything you haven't found yet.

No title list ships hardcoded. Every title is a small JSON file, so the mod fits whatever your server is about — fantasy ranks, meme titles, lore-driven achievements, whatever you want.

- **Loader:** NeoForge
- **Minecraft:** 1.21.1
- **Dependencies:** None required. [[NeoEssentials](https://modrinth.com/mod/neoessentials)](https://modrinth.com/mod/neoessentials) integration is automatic if present.
- **License:** [[Custom — free to use, credit required, no resale](https://claude.ai/cowork/LICENSE)](LICENSE)

---

## Table of contents

- [[How it looks in-game](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#how-it-looks-in-game)](#how-it-looks-in-game)
- [[How it works](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#how-it-works)](#how-it-works)
- [[Writing your own titles](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#writing-your-own-titles)](#writing-your-own-titles)
- [[Loot table integration](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#loot-table-integration)](#loot-table-integration)
- [[NeoEssentials chat integration](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#neoessentials-chat-integration)](#neoessentials-chat-integration)
- [[Starter title pack](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#starter-title-pack)](#starter-title-pack)
- [[Features at a glance](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#features-at-a-glance)](#features-at-a-glance)
- [[License](https://claude.ai/cowork/cse_01YHRQVPxpUM3ipUvYSXmizw?artifact=a73df3dd-6936-49f0-9e69-904df7c5c8f5#license)](#license)

---

## How it looks in-game

The `/title` menu is a real inventory-style grid, not a text list or a command you have to memorize the arguments for:

- Every slot you've unlocked shows an icon with a border color for its rarity.
- Anything you haven't found yet is a plain `?` — no name, no rarity hint, no spoilers.
- Titles are grouped by rarity automatically, lowest to highest.
- Click a collected title to make it your active one. It sticks across logins.

| Rarity | Border color |
|---|---|
| Common | Green |
| Rare | Blue |
| Epic | Purple |
| Legendary | Gold |
| Unique / S-Class | Red |

*(Colors are just the defaults this mod ships styled around — nothing stops you from re-theming per title, since color is part of each title's own display text.)*

## How it works

1. **Find a scroll.** A Title Scroll is one item, reused for every title — which title it grants is stored in a small data component on that specific stack, not a separate item per title. That means adding a new title never touches Java code, and a Title Scroll drops from any loot table (vanilla structures, [[Lootr](https://modrinth.com/mod/lootr)](https://modrinth.com/mod/lootr) chests, or any other loot-table-driven mod) exactly like any other item.
2. **Right-click to unlock.** New title → added to your collection, scroll consumed, chat message confirms it. Already have that title? The scroll is **not consumed** — hand it off to someone who doesn't have it yet.
3. **Open `/title`** any time to browse what you've found and pick your active title.

## Writing your own titles

Drop a file at `data/<your_namespace>/titles/<id>.json`:

```json
{
  "display": "&6Kitsune",
  "rarity": "unique",
  "flavor_text": "Outfoxed the impossible."
}
```

- `display` — required. Supports legacy `&`-color codes, including multiple colors in one title for a gradient look.
- `rarity` — optional, defaults to `"common"`. Purely a label your own systems (like loot tables) can use to scale rewards — the mod doesn't hardcode any rarity list.
- `flavor_text` — optional lore line shown under the title in the GUI.

Run vanilla's own `/reload` and new titles are live — no recompiling, no restart.

Granting a title from a loot table is one `set_components` function on the scroll item:

```json
{
  "type": "minecraft:item",
  "name": "titlescrolls:title_scroll",
  "functions": [
    { "function": "minecraft:set_components", "components": { "titlescrolls:grants_title": "kitsune" } }
  ]
}
```

or straight from the console:

```
/give @p titlescrolls:title_scroll[titlescrolls:grants_title="kitsune"]
```

## Loot table integration

Since granting a title is just a normal loot table entry, you can scale how often better titles show up using a plain `minecraft:random_chance` condition per pool — no extra mod required. Example, added straight into a structure's existing loot table:

```json
{
  "rolls": 1,
  "conditions": [{ "condition": "minecraft:random_chance", "chance": 0.08 }],
  "entries": [
    { "type": "minecraft:item", "weight": 1, "name": "titlescrolls:title_scroll",
      "functions": [{ "function": "minecraft:set_components", "components": { "titlescrolls:grants_title": "rookie" } }] }
  ]
}
```

Stack one pool per rarity tier with its own chance, and higher-value loot zones (a stronghold vs. a village house) or boss fights (Warden, Wither, Ender Dragon) can get noticeably better odds at your best titles. A common progression used in testing:

| Zone tier | Common | Rare | Epic | Legendary | Unique |
|---|---|---|---|---|---|
| Low (village houses, ruined portals) | 8% | — | — | — | — |
| Mid (mineshafts, shipwrecks, outposts) | 15% | 5% | — | — | — |
| High (fortress rooms, ocean monument, trial chambers) | 20% | 10% | 3% | — | — |
| End-game (strongholds, bastion treasure, ancient city) | 25% | 15% | 8% | 2% | — |
| Top-tier (woodland mansion, end city) | 25% | 18% | 12% | 5% | 0.5% |
| Boss kills (Warden, Wither, Ender Dragon) | — | — | 35% | 10% | 1% |

Fully independent per-pool rolls, so a single loot event can theoretically hit more than one tier at once — that's expected and just means an extra-lucky pull.

## [NeoEssentials](https://modrinth.com/mod/neoessentials) chat integration

If [NeoEssentials](https://modrinth.com/mod/neoessentials) is installed, Title Scrolls automatically registers an `{active_title}` chat placeholder — nothing to configure, it's detected at boot. Add it to NeoEssentials' own chat-format string and a player's active title shows up right in chat next to their existing rank:

```json
"default": "<{neoessentials_prefix}&7[{active_title}&7] {neoessentials_displayname} {neoessentials_suffix}> {MESSAGE}"
```

produces something like:

```
<[Owner] [Kitsune] PlayerName> hey everyone
```

NeoEssentials is **entirely optional**. Everything (unlocking, the GUI, persistence) works the same with or without it; you just lose the automatic chat-tag placeholder if it's absent.

## Starter title pack

Not sure where to start writing your own titles? Grab the **Starter Title Pack** from the [[Modrinth page](https://modrinth.com/mod/title-scrolls)](https://modrinth.com/mod/title-scrolls) — a ready-to-use datapack with 34 example titles across all five rarity tiers, each with its own flavor text and (Epic and above) a hand-picked multi-color display name. Drop it in `world/datapacks/`, `/reload`, and you have a working title set on day one. Edit, delete, or replace any of it freely — it's just JSON.

## Features at a glance

- One reusable item — no per-title item registration, ever.
- Persistent per-player storage (survives logout/relogin) via NeoForge's Data Attachment API.
- A real inventory-grid GUI grouped by rarity, not a chat menu or a command you have to already know the syntax for.
- Undiscovered titles are a full mystery — no name, no rarity leak, nothing until you actually find them.
- Duplicate-safe: an already-owned scroll isn't consumed, so it stays tradeable.
- Zero titles hardcoded — completely data-driven via datapack JSON, hot-reloadable with `/reload`.
- Optional, auto-detected NeoEssentials chat placeholder integration.
- Works with any loot-table-driven mod (Lootr included) since granting a title is just a normal item + data component.

## License

Free to use and include in any modpack (paid or free), with credit to the original author, **Telmarine**. Not for resale or repackaging as a paid product on its own. Full terms in the [[LICENSE](https://claude.ai/cowork/LICENSE)](LICENSE) file.
