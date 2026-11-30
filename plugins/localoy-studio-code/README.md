# localoy-studio-code

Claude Code plugin that drives Localoy Studio, the video editor, from Claude
on your own Claude plan. Claude writes small JSON batches of Studio actions
and runs each with `bin/studio-run` (code mode); `.mcp.json` registers the
same pipe as an MCP server. Actions that bill your Localoy account (a clean
export, Studio's picture checks, generated media) are held until you say yes.

Install:

```bash
claude plugin marketplace add localoy-ai/studio-claude-plugin
claude plugin install localoy-studio-code@localoy
```

Needs Localoy Studio 0.2.1 or newer, opened once and signed in, and running
while you edit; Python 3 as `python3`. Install, costs and usage: see the
README at the root of this repository.
