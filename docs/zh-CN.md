# GAME-Z · 简体中文

用 AI 找下一款想玩的游戏，比较同类产品，或挑选发行窗口。**Skill** 帮助模型选择研究方法，**MCP** 让它只读查询订阅范围内的 GAME-Z 数据。

### 自动接入

Node.js ≥ 22.18 · 在终端和客户端中设置 `GAMEZ_API_KEY`。任选一条命令。只检测到一个客户端时自动配置，否则按提示选择，也可以用 `--client` 指定。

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


再次运行安装器可升级未修改的官方 Skill。遇到本地修改会停止。重启客户端并新建对话，可用以下命令检查连接。

```sh
npx @game-z/connect@latest doctor --lang zh-CN
```

### 选择接入方式

**已连接 MCP** 且客户端支持 Agent Skills 时，运行下方命令，按提示选择客户端即可。

```sh
npx skills add game-z-com/skills --skill game-z
```

**手动接入**　在 GAME-Z 用户菜单的「API 密钥」中创建密钥。选择支持 Streamable HTTP 的远程 MCP 客户端，填入下方地址，在凭证设置中用真实密钥替换占位符。没有 Skill 也能查询。

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

### 从查余额到做研究

```text
我在 GAME-Z 还剩多少积分？只查余额。
```

```text
我喜欢一个人玩 PC 游戏。只用免费数据，推荐 3 款即将推出的游戏，离线玩法未确认的请标明。
```

```text
未来半年 PC 角色扮演游戏集中在哪些月份发售？按月统计，把官方定档和预估分开。需要扣点时先报价，等我确认。
```

查余额和指标定义不消耗 GAME-Z 积分。深度研究可能扣点，模型费用另计。缺少数据不代表评分为零。

[查看 MCP 使用指南](https://game-z.com/doc/zh-CN/mcp)
