# GAME-Z · English

Ask your AI assistant what to play next, which titles compete for the same audience, or when to launch. The **Skill** guides the research. **MCP** gives your assistant read-only access to the GAME-Z data covered by your subscription.

### Guided setup

Node.js ≥ 22.18 · Set `GAMEZ_API_KEY` for both your terminal and client. Use either command below. With one detected client, setup runs automatically. Otherwise choose a client or specify its ID with `--client`.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

```sh
npx @game-z/connect@latest --list
npx @game-z/connect@latest --client qwen
```


Run the installer again to update unchanged official Skill files. Local edits are preserved. Restart the client, start a new chat and check the connection.

```sh
npx @game-z/connect@latest doctor --lang en-US
```

### Choose a connection method

**Already connected?** If your client supports Agent Skills, install the research guide and select your client when prompted.

```sh
npx skills add game-z-com/skills --skill game-z
```

**Manual connection.** In GAME-Z, create a Data Key under API keys. In a client that supports remote MCP over Streamable HTTP, add the URL and set the authorization header through its secret settings. Replace the placeholder with your key. You can use MCP without the Skill.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

### Try three questions

```text
How many GAME-Z points do I have left? Check my balance only.
```

```text
I play solo on PC. Suggest three upcoming games using free data only. Flag any unconfirmed offline support.
```

```text
Compare the next six months of PC RPG launches by month. Separate confirmed dates from estimates. Quote any extra cost and wait for my approval.
```

Balance checks and metric definitions cost zero GAME-Z points. Detailed research may cost points. Model fees are separate. Missing data is not a zero score.

[Read the MCP guide](https://game-z.com/doc/en-US/mcp)
