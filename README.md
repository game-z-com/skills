# GAME-Z Skills

Research games, compare competitors and plan release windows with GAME-Z. The skill helps your agent choose metrics, distinguish estimates from confirmed facts, and check costs before requesting paid data.

## OpenCode

Already connected to GAME-Z MCP? Install the skill for your user account.

```sh
npx skills add game-z-com/skills --skill game-z -a opencode -g
```

For a new connection, use the [GAME-Z Connect](https://www.npmjs.com/package/@game-z/connect) installer instead. It includes the same skill and configures the remote MCP service.

```sh
npx @game-z/connect@latest
```

Restart OpenCode and start a new chat. Try “Using only free GAME-Z definitions, how does visual quality differ from art appeal?”

Installing a skill does not grant access to subscriber data. Live queries require an active subscription and a configured connection. Never paste credentials into chat. Research may consume data points.
