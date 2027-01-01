# GAME-Z · 日本語

次に遊ぶゲームを探したり、競合作品を比較したり、発売時期を検討したりできます。**Skill** は AI に調査の進め方を教え、**MCP** は契約範囲内の GAME-Z データを読み取り専用で提供します。

### 自動設定

Node.js ≥ 22.18 · 端末とクライアントの両方に `GAMEZ_API_KEY` を設定し、以下のどちらかを実行します。検出されたクライアントが 1 つなら自動設定されます。それ以外は一覧から選ぶか `--client` で指定します。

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


再実行すると未編集の公式 Skill が更新されます。編集したファイルは上書きしません。クライアントを再起動し、新しい会話を開いて接続を確認します。

```sh
npx @game-z/connect@latest doctor --lang ja-JP
```

### 接続方法を選ぶ

**MCP に接続済みの場合**　Agent Skills 対応のクライアントなら、次のコマンドを実行して利用先を選びます。

```sh
npx skills add game-z-com/skills --skill game-z
```

**手動設定**　GAME-Z のユーザーメニューで「API キー」を作成します。Streamable HTTP でリモート MCP に接続できるクライアントに下記の URL を登録し、認証設定でプレースホルダーをキーに置き換えます。Skill がなくても検索できます。

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

### 質問例

```text
GAME-Z のポイント残高だけ教えて。
```

```text
PC で一人で遊びたいです。無料データだけで発売予定の作品を 3 本すすめて。オフライン対応が未確認なら明記して。
```

```text
今後半年間の PC 向け RPG の発売本数を月別に集計して。公式発表と予測は分けて。ポイントが必要なら見積もりを出して、私の承認を待って。
```

残高と指標の定義の確認は無料です。詳しい調査ではポイントを消費する場合があります。モデルの利用料金は別です。データなしは 0 点を意味しません。

[MCP ガイドを見る](https://game-z.com/doc/ja-JP/mcp)
