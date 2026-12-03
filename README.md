# claude-skills

A plugin marketplace for Claude with my agent skills. Add it once, then install any skill by name. No git commands needed.

| Skill | What it does |
| --- | --- |
| [product-story-deck](https://github.com/rifqioe/product-story-deck) | Plans and builds a product story deck: problem, concept, how it works (in plain words and in detail), prototypes on devices, impact, roadmap. Installs the two skills below with it. |
| [figma-to-html-prototype](https://github.com/rifqioe/figma-to-html-prototype) | Turns Figma frames into an interactive, animated single-file HTML prototype in a phone or laptop frame. |
| [architecture-to-simple-flow](https://github.com/rifqioe/architecture-to-simple-flow) | Turns a big architecture diagram (HLD, topology) into a simple flow in two views, General and Detail. |

## Install

### Claude Code

Inside a session:

```
/plugin marketplace add rifqioe/claude-skills
/plugin install product-story-deck@claude-skills
```

Or from your terminal:

```bash
claude plugin marketplace add rifqioe/claude-skills
claude plugin install product-story-deck@claude-skills
```

Installing `product-story-deck` also installs `figma-to-html-prototype` and `architecture-to-simple-flow`. To install only one of those, use its name instead, for example `/plugin install figma-to-html-prototype@claude-skills`.

Run `/plugin` to browse everything in the marketplace. To get updates later: `claude plugin marketplace update claude-skills`.

Claude Code downloads the skills with git in the background, so git has to be installed on your computer. You don't run any git commands yourself.

### Claude apps (claude.ai, desktop)

1. Open Customize > Plugins.
2. Choose Add > Add marketplace and enter `rifqioe/claude-skills`.
3. Install the skills you want from the list.

## Adding a new skill

A skill can live in its own repo or inside this one.

**In its own repo** (like the three above):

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
