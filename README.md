# GAME-Z Skills

![GAME-Z · Pixel City](https://raw.githubusercontent.com/game-z-com/skills/9b3de59477e5960928551efd2c439c2b78c1bc6c/assets/pixel-city.svg)

Research upcoming games, compare competitors and plan release windows with your AI assistant.

[English](docs/en-US.md) · [简体中文](docs/zh-CN.md) · [繁體中文](docs/zh-TW.md) · [日本語](docs/ja-JP.md) · [한국어](docs/ko-KR.md) · [Français](docs/fr-FR.md) · [Español](docs/es-ES.md) · [Português](docs/pt-BR.md) · [Deutsch](docs/de-DE.md) · [Русский](docs/ru-RU.md)

## Connect your assistant

Use Node.js 22.18+ and an active GAME-Z subscription. Create a Data Key in your GAME-Z account and set `GAMEZ_API_KEY` in both the terminal and your client. Never paste a key into chat.

Run either command to install the research Skill and configure read-only MCP access.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

The installer checks user configuration directories. It selects a single detected client or asks you to choose. Use `--list` to inspect paths and `--client` to select a target explicitly. Rerun to upgrade unmodified official files. Local edits stop the upgrade.

```sh
npx @game-z/connect@latest --list
npx @game-z/connect@latest --client qwen
npx @game-z/connect@latest doctor --client qwen
```

## Already connected to MCP?

Install only the Skill in a compatible agent. Restart the client and open a new conversation.

```sh
npx skills add game-z-com/skills --skill game-z
```

## Try it

```text
Using free GAME-Z definitions, explain how visual quality differs from art appeal.
```

```text
Compare PC RPG releases over the next six months. Separate announced dates from estimates.
Show me the cost and wait for approval before spending any points.
```

[GAME-Z](https://game-z.com) · [Skill](https://github.com/game-z-com/skills/tree/main/skills/game-z) · [npm](https://www.npmjs.com/package/@game-z/connect)
