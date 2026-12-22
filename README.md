# Animatix Agent Skill

Agent skill for [Animatix](https://animatix.dev), an MCP server serving interactive UI animations (React TSX or standalone HTML) and animated SVG icons for coding agents.

The skill tells agents when to call Animatix before writing motion from scratch, which of the four MCP tools to use, how to search by motion and feel, and what to check before shipping (reduced motion, GPU-friendly properties, token matching, cleanup on unmount, and mobile/desktop verification).

## Install

```bash
npx skills add Dionisselami/animatix-skill -y
```

Or install directly from Animatix's discovery endpoint:

```bash
npx skills add https://animatix.dev --skill animatix -y
```

Without `npx`, agents can read the skill file directly at `https://animatix.dev/SKILL.md`.

## Connect the MCP server

Add Animatix to your MCP client with an API key from [animatix.dev/dashboard](https://animatix.dev/dashboard):

```json
{
  "mcpServers": {
    "animatix": {
      "url": "https://animatix.dev/mcp",
      "headers": {
        "Authorization": "Bearer amx_YOUR_KEY"
      }
    }
  }
}
```

Client setup docs: [animatix.dev/docs](https://animatix.dev/docs)

Skill overview and discovery index: [animatix.dev/skills](https://animatix.dev/skills)

## License

MIT
