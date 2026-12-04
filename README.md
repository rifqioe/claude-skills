# claude-skills

A plugin marketplace for Claude with my agent skills. Add it once, then install any skill by name. No git commands needed.

| Skill | What it does |
| --- | --- |
| [product-story-deck](https://github.com/rifqioe/product-story-deck) | Plans and builds a product story deck: problem, concept, how it works (in plain words and in detail), prototypes on devices, impact, roadmap. Installs the two skills below with it. |
| [figma-to-html-prototype](https://github.com/rifqioe/figma-to-html-prototype) | Turns Figma frames into an interactive, animated single-file HTML prototype in a phone or laptop frame. |
| [architecture-to-simple-flow](https://github.com/rifqioe/architecture-to-simple-flow) | Turns a big architecture diagram (HLD, topology) into a simple flow in two views, General and Detail. |
| [diagram-kit](https://github.com/rifqioe/diagram-kit) | Draws sequence and HLD (architecture) diagrams from a JSON/YAML spec, as .excalidraw, .svg, .png and .drawio. |
| [roblox-model-forge](https://github.com/rifqioe/roblox-model-forge) | Turns a reference image into a low-poly Roblox model split into colourable parts, in your own Blender (Hunyuan3D-2 makes the base shape), as one FBX with a palette. Fork of [UIverse's skill](https://github.com/VynoxGames/claude-roblox-blender-skill-uiverse) (MIT). |

## Install

Installing `product-story-deck` also installs `figma-to-html-prototype` and `architecture-to-simple-flow`. To install only one of those, use its name instead of `product-story-deck` in the commands below.

Pick the way that matches where you use Claude.

### Option A: Terminal (PowerShell, Terminal, bash)

This works for Claude Code and for the Code tab of the Claude desktop app, which share the same plugins. Type in a normal terminal, not in a Claude chat:

```bash
claude plugin marketplace add rifqioe/claude-skills
claude plugin install product-story-deck@claude-skills
```

**Windows: `claude` is not recognized?** Claude Code is installed in `%USERPROFILE%\.local\bin`, which is often not on PATH. Run it by its full path in PowerShell:

```powershell
& "$HOME\.local\bin\claude.exe" plugin marketplace add rifqioe/claude-skills
& "$HOME\.local\bin\claude.exe" plugin install product-story-deck@claude-skills
```

To make plain `claude` work from now on, add that folder to your PATH once, then open a new PowerShell window:

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$HOME\.local\bin", "User")
```

If there is no `claude.exe` there at all, install Claude Code first: `irm https://claude.ai/install.ps1 | iex`.

Restart Claude Code (or start a new session in the desktop app) to load the skills. Check with `claude plugin list`.

### Option B: Inside a Claude Code session in the terminal

Start `claude` in a terminal, then type these in its chat:

```
/plugin marketplace add rifqioe/claude-skills
/plugin install product-story-deck@claude-skills
```

`/plugin` commands are typed into Claude Code, not into PowerShell. In the Claude desktop app, `/plugin` only opens the official marketplace, so use option A or C there.

### Option C: Claude apps (claude.ai, Claude desktop chat)

1. Open Customize > Plugins.
2. Choose Add > Add marketplace and enter `rifqioe/claude-skills`.
3. Install `product-story-deck` (or any skill you want) from the list.

### Notes

- Claude Code downloads the skills with git in the background, so git has to be installed. You don't run any git commands yourself.
- Updates later: `claude plugin marketplace update claude-skills`, then `claude plugin update product-story-deck@claude-skills`.
  If the update fails with `Host key verification failed` (no SSH key for GitHub), uninstall the plugin and install it again: the install falls back to HTTPS.
- Remove: `claude plugin uninstall product-story-deck@claude-skills`.

## Adding a new skill

A skill can live in its own repo or inside this one.

**In its own repo** (like the ones above):

1. Put `SKILL.md` at the root of the repo.
2. Add `.claude-plugin/plugin.json` with at least `name`, `description` and `version`. If the skill uses other skills from this marketplace, list them in `dependencies`.
3. Add an entry to `.claude-plugin/marketplace.json` here:

   ```json
   {"name": "my-skill", "source": {"source": "github", "repo": "rifqioe/my-skill"}, "description": "..."}
   ```

**Inside this repo:**

1. Create `plugins/my-skill/SKILL.md` and `plugins/my-skill/.claude-plugin/plugin.json`.
2. Add an entry with a relative source:

   ```json
   {"name": "my-skill", "source": "./plugins/my-skill", "description": "..."}
   ```

Then check the result with `claude plugin validate .` and push. Anyone who already added the marketplace gets the new skill after `claude plugin marketplace update claude-skills`.

## License

MIT
