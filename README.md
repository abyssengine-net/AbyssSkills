# AbyssEngine skills

Skills for AI coding agents that help make games with [AbyssEngine](https://abyssengine.net): Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and the other tools that read the open [Agent Skills](https://agentskills.io) format. Each skill teaches an agent one kind of task the way the engine expects it, and links to the [manual](https://abyssengine.net/docs) for the rest.

| Skill | For |
| ----- | --- |
| [abyss-components-and-systems](skills/abyss-components-and-systems/SKILL.md) | A game's C# code: components, systems, plugins, and Rust components |
| [abyss-scenes-prefabs-assets](skills/abyss-scenes-prefabs-assets/SKILL.md) | Scenes, prefabs and assets, and loading them by the keys the build generates |
| [abyss-ui-and-input](skills/abyss-ui-and-input/SKILL.md) | UI documents, style sheets, and input actions |
| [abyss-building-games](skills/abyss-building-games/SKILL.md) | Building and shipping a game, from the editor or the command line |
| [abyss-editing-scenes](skills/abyss-editing-scenes/SKILL.md) | Reading and editing scene and prefab files by hand |

The skills are written for the latest engine release; each says which in its `metadata`.

## Install

Copy the folders under `skills/` into your game's project, where your tool looks for skills:

- `.agents/skills/` — the shared location, read by Codex, Cursor and others;
- `.claude/skills/` — Claude Code.

Or into the same folders in your home directory, to have them in every project. For example, in a game's folder:

```sh
git clone --depth 1 https://github.com/abyssengine-net/AbyssSkills.git /tmp/abyss-skills
mkdir -p .agents/skills .claude/skills
cp -r /tmp/abyss-skills/skills/* .agents/skills/
cp -r /tmp/abyss-skills/skills/* .claude/skills/
```

Your agent then uses a skill when a task matches its description, or when you name it.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option, as the engine is. © Null Software LLC, 2026.
