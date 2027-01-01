# GAME-Z · Português

Descubra seu próximo jogo, compare concorrentes ou escolha uma janela de lançamento. A **Skill** orienta a pesquisa e o **MCP** dá acesso somente para leitura aos dados da sua assinatura do GAME-Z.

### Instalação guiada

Node.js ≥ 22.18 · Defina `GAMEZ_API_KEY` no terminal e no cliente. Execute um dos comandos. Se apenas um cliente for detectado, a configuração será automática. Caso contrário, escolha um cliente ou use `--client`.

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


Execute novamente para atualizar a Skill oficial sem sobrescrever alterações locais. Reinicie o cliente, abra uma nova conversa e verifique a conexão.

```sh
npx @game-z/connect@latest doctor --lang pt-BR
```

### Escolha como se conectar

**Já conectou o MCP?** Se o cliente for compatível com Agent Skills, execute o comando e escolha o cliente.

```sh
npx skills add game-z-com/skills --skill game-z
```

**Conexão manual.** Crie uma chave em Chaves de API no menu da sua conta GAME-Z. Em um cliente com suporte a MCP remoto via Streamable HTTP, adicione a URL abaixo e substitua o marcador entre sinais de menor e maior pela chave nas configurações de autenticação. A Skill é opcional.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

### Três perguntas para começar

```text
Quantos pontos ainda tenho no GAME-Z? Consulte apenas o saldo.
```

```text
Gosto de jogar sozinho no PC. Recomende três jogos que serão lançados em breve usando só dados gratuitos. Avise se o modo offline ainda não foi confirmado.
```

```text
Compare os lançamentos mensais de RPGs para PC nos próximos seis meses. Separe datas oficiais de estimativas. Antes de gastar pontos, informe o custo e aguarde minha aprovação.
```

A consulta de saldo e das definições das métricas é gratuita. Pesquisas detalhadas podem consumir pontos. O uso do modelo é cobrado à parte. Um dado ausente não equivale a zero.

[Ver o guia do MCP](https://game-z.com/doc/pt-BR/mcp)
