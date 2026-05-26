# Game 3D Skills

Reusable agent skills for building Web3D games and simulations.

## Included Skills

- `chengdu-theme-park-tycoon`: Creates a low-poly Three.js Theme Park Tycoon simulation based on Chengdu Chunxi Road and Taikoo Li.

## Use With Agents

Codex can discover repo-scoped skills from `.agents/skills` when working inside this repository.

To generate the Chengdu theme park game:

```powershell
python .agents\skills\chengdu-theme-park-tycoon\scripts\create_theme_park.py --output theme-park-tycoon.html
```

For Claude Code, OpenClaw, Hermes, or other agents, point the agent at `.agents/skills/chengdu-theme-park-tycoon` or copy that folder into the agent's skill directory.
