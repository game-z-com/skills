# GAME-Z · 繁體中文

讓 AI 幫你找下一款想玩的遊戲、比較同類作品，或挑選上市時機。**Skill** 引導研究步驟，**MCP** 則讓 AI 以唯讀方式查詢訂閱範圍內的 GAME-Z 資料。

### 自動設定

Node.js ≥ 22.18 · 請在終端機和用戶端設定 `GAMEZ_API_KEY`，並擇一執行以下指令。僅偵測到一個用戶端時會自動設定，否則請依提示選擇，也能用 `--client` 指定。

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


重新執行安裝程式可更新未修改的官方 Skill，遇到本機修改會停止。重新啟動用戶端並開啟新對話，再檢查連線。

```sh
npx @game-z/connect@latest doctor --lang zh-TW
```

### 選擇連線方式

**已連接 MCP** 且用戶端支援 Agent Skills 時，執行下方指令，再依提示選擇用戶端。

```sh
npx skills add game-z-com/skills --skill game-z
```

**手動設定**　在 GAME-Z 使用者選單的「API 金鑰」建立金鑰。用戶端須支援透過 Streamable HTTP 連接遠端 MCP。填入下列網址，在憑證設定中以實際金鑰取代預留文字。未安裝 Skill 也能查詢。

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

### 從查詢餘額到市場研究

```text
我的 GAME-Z 點數還剩多少？只查餘額。
```

```text
我喜歡在電腦上單人遊玩。只用免費資料推薦 3 款即將推出的遊戲，並註明哪些尚未確認可離線遊玩。
```

```text
未來半年，PC 角色扮演遊戲集中在哪幾個月上市？請按月統計，區分官方公布與預估日期。如需扣點，先報價並等我確認。
```

查詢餘額和指標定義不扣 GAME-Z 點數。深入研究可能扣點，模型費用另計。缺少資料不等於零分。

[查看 MCP 使用指南](https://game-z.com/doc/zh-TW/mcp)
