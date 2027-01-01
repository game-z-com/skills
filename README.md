# GAME-Z Skills

![GAME-Z · Pixel City](./assets/pixel-city.svg)

**Game discovery · Competitor research · Release planning**

[English](#english) · [简体中文](#简体中文) · [繁體中文](#繁體中文) · [日本語](#日本語) · [한국어](#한국어) · [Français](#français) · [Español](#español) · [Português](#português) · [Deutsch](#deutsch) · [Русский](#русский)

[GAME-Z](https://game-z.com) · [Skill](https://github.com/game-z-com/skills/tree/main/skills/game-z) · [npm](https://www.npmjs.com/package/@game-z/connect)

## English

Ask your AI assistant what to play next, which titles compete for the same audience, or when to launch. The **Skill** guides the research. **MCP** gives your assistant read-only access to the GAME-Z data covered by your subscription.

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

**Optional guided setup.** For a supported client, run either command with Node.js 22.18+. The installer sets up both components for one client only. Check the target with `npx @game-z/connect@latest --help` first. For other clients use the manual steps above.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

Set `GAMEZ_API_KEY` for both the installer and the client. A key entered at the hidden prompt is saved in a local plain-text file. Never paste it into chat. Restart the client and start a new chat. For guided installations, check the connection with:

```sh
npx @game-z/connect@latest doctor --lang en-US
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

## 简体中文

用 AI 找下一款想玩的游戏，比较同类产品，或挑选发行窗口。**Skill** 帮助模型选择研究方法，**MCP** 让它只读查询订阅范围内的 GAME-Z 数据。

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

**可选的一键安装**　需要 Node.js 22.18+。安装器会同时配置 MCP 和 Skill，目前只适配一种客户端。先用 `npx @game-z/connect@latest --help` 核对目标，匹配后任选一条命令。其他客户端请按上方步骤手动接入。

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

让安装器和客户端都能读取 `GAMEZ_API_KEY`。在隐藏提示中输入的密钥会以明文保存到本机文件，请勿在聊天中发送。重启客户端并新建对话。一键安装后可用以下命令检查连接。

```sh
npx @game-z/connect@latest doctor --lang zh-CN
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

## 繁體中文

讓 AI 幫你找下一款想玩的遊戲、比較同類作品，或挑選上市時機。**Skill** 引導研究步驟，**MCP** 則讓 AI 以唯讀方式查詢訂閱範圍內的 GAME-Z 資料。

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

**一鍵安裝**　需有 Node.js 22.18 以上版本。安裝程式會同時設定 MCP 和 Skill，目前僅支援一種用戶端。先用 `npx @game-z/connect@latest --help` 確認是否適用，再擇一執行。其他用戶端請手動設定。

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

請讓安裝程式和用戶端都能讀取 `GAMEZ_API_KEY`。在隱藏輸入提示中填寫的金鑰會以明文儲存於本機檔案，請勿貼到對話中。重新啟動用戶端並開啟新對話。一鍵安裝後可用以下指令檢查連線。

```sh
npx @game-z/connect@latest doctor --lang zh-TW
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

## 日本語

次に遊ぶゲームを探したり、競合作品を比較したり、発売時期を検討したりできます。**Skill** は AI に調査の進め方を教え、**MCP** は契約範囲内の GAME-Z データを読み取り専用で提供します。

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

**自動設定**　Node.js 22.18 以上が必要です。MCP と Skill をまとめて設定できますが、対応クライアントは現在 1 種類です。`npx @game-z/connect@latest --help` で対象を確認し、該当する場合はどちらかを実行してください。それ以外は手動で設定します。

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

インストーラーとクライアントの両方で `GAMEZ_API_KEY` を設定します。非表示の入力欄に直接入力したキーは端末に平文で保存されます。チャットには貼り付けないでください。再起動後に新しい会話を始めます。自動設定後の接続確認には次のコマンドを使います。

```sh
npx @game-z/connect@latest doctor --lang ja-JP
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

## 한국어

AI와 함께 다음에 즐길 게임을 찾고, 경쟁작을 비교하고, 출시 시기를 검토하세요. **Skill**은 조사 방법을 안내하고 **MCP**는 구독 범위에 포함된 GAME-Z 데이터를 읽기 전용으로 제공합니다.

### 연결 방법 선택

**이미 MCP를 연결했다면** Agent Skills를 지원하는 클라이언트에서 다음 명령을 실행하고 사용할 클라이언트를 선택하세요.

```sh
npx skills add game-z-com/skills --skill game-z
```

**수동 연결**　GAME-Z 사용자 메뉴의 API 키 항목에서 키를 만드세요. Streamable HTTP 방식의 원격 MCP를 지원하는 클라이언트에 아래 주소를 등록하고 인증 설정에서 자리표시자를 실제 키로 바꾸세요. Skill 없이도 조회할 수 있습니다.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

**자동 설치**　Node.js 22.18 이상이 필요합니다. MCP와 Skill을 함께 설치하며 현재 한 가지 클라이언트만 지원합니다. `npx @game-z/connect@latest --help`로 대상을 확인한 뒤 아래 명령 중 하나를 실행하세요. 그 외에는 수동으로 연결하세요.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

설치 프로그램과 클라이언트 모두에서 `GAMEZ_API_KEY`를 설정하세요. 숨김 입력란에 입력한 키는 로컬 파일에 평문으로 저장됩니다. 채팅에 키를 붙여 넣지 마세요. 클라이언트를 다시 시작하고 새 대화를 여세요. 자동 설치 후에는 다음 명령으로 연결을 확인할 수 있습니다.

```sh
npx @game-z/connect@latest doctor --lang ko-KR
```

### 질문 예시

```text
GAME-Z 잔여 포인트만 알려 줘.
```

```text
PC에서 혼자 즐길 출시 예정작 3개를 무료 자료만으로 추천해 줘. 오프라인 지원 여부가 확인되지 않았다면 표시해 줘.
```

```text
앞으로 6개월간 PC RPG 출시작 수를 월별로 비교해 줘. 공식 발표와 예상 일정을 구분하고, 포인트가 필요하면 먼저 견적을 보여 주고 내 승인을 기다려 줘.
```

잔여 포인트와 지표 정의 조회는 무료입니다. 심층 조사에는 포인트가 들 수 있으며 모델 이용료는 별도입니다. 데이터가 없다고 해서 0점은 아닙니다.

[MCP 사용 안내](https://game-z.com/doc/ko-KR/mcp)

## Français

Trouvez votre prochain jeu, comparez des titres concurrents ou choisissez une période de lancement. Le **Skill** guide la recherche. **MCP** donne à votre assistant un accès en lecture seule aux données GAME-Z incluses dans votre abonnement.

### Choisir une méthode de connexion

**MCP est déjà connecté ?** Si votre client accepte les Agent Skills, lancez cette commande et sélectionnez votre client.

```sh
npx skills add game-z-com/skills --skill game-z
```

**Configuration manuelle.** Créez une clé dans la rubrique Clés API de votre compte GAME-Z. Dans un client compatible avec MCP distant via Streamable HTTP, ajoutez cette URL et remplacez le texte entre chevrons par votre clé dans les paramètres d’authentification. Le Skill est facultatif.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

**Installation guidée.** Avec Node.js 22.18 ou plus récent, utilisez une seule des commandes ci-dessous. La configuration automatique de MCP et du Skill prend en charge un seul client. Vérifiez son nom avec `npx @game-z/connect@latest --help`. Pour les autres clients, suivez la procédure manuelle.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

Définissez `GAMEZ_API_KEY` pour le client et le programme d’installation. Une clé saisie à l’invite masquée est enregistrée en clair sur votre appareil. Ne la collez jamais dans une conversation. Redémarrez le client et ouvrez une nouvelle discussion. Après l’installation guidée, vérifiez la connexion avec cette commande.

```sh
npx @game-z/connect@latest doctor --lang fr-FR
```

### Trois questions à essayer

```text
Combien de points GAME-Z me reste-t-il ? Vérifie uniquement mon solde.
```

```text
Je joue en solo sur PC. Propose trois jeux à venir en utilisant uniquement les données gratuites. Précise si le mode hors ligne reste à confirmer.
```

```text
Compare le nombre de RPG sur PC prévus chaque mois pour les six prochains mois. Sépare les dates annoncées des estimations. Indique le coût et attends mon accord avant de dépenser des points.
```

Le solde et les définitions des indicateurs sont gratuits. Les recherches approfondies peuvent coûter des points. Le modèle est facturé séparément. Une valeur manquante ne vaut pas zéro.

[Consulter le guide MCP](https://game-z.com/doc/fr-FR/mcp)

## Español

Encuentra tu próximo juego, compara títulos rivales o elige una fecha de lanzamiento. La **Skill** orienta la investigación y **MCP** permite consultar en modo de solo lectura los datos de GAME-Z incluidos en tu suscripción.

### Elige cómo conectarte

**¿Ya tienes MCP conectado?** Si tu cliente admite Agent Skills, ejecuta este comando y selecciona el cliente.

```sh
npx skills add game-z-com/skills --skill game-z
```

**Conexión manual.** Crea una clave en la sección Claves API de tu cuenta de GAME-Z. En un cliente compatible con MCP remoto mediante Streamable HTTP, añade esta URL y sustituye el marcador entre ángulos por tu clave en los ajustes de autenticación. Puedes consultar datos sin instalar la Skill.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

**Instalación guiada.** Requiere Node.js 22.18 o superior. El instalador configura MCP y la Skill en un único cliente compatible. Comprueba cuál es con `npx @game-z/connect@latest --help` y ejecuta uno de estos comandos si corresponde. Para otros clientes, usa la conexión manual.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

Define `GAMEZ_API_KEY` para el instalador y el cliente. La clave que introduzcas en el campo oculto se guardará en texto plano en tu equipo. Nunca la pegues en el chat. Reinicia el cliente y abre una conversación nueva. Tras la instalación guiada, comprueba la conexión con este comando.

```sh
npx @game-z/connect@latest doctor --lang es-ES
```

### Tres preguntas para empezar

```text
¿Cuántos puntos de GAME-Z me quedan? Consulta solo el saldo.
```

```text
Juego en solitario en PC. Recomiéndame tres próximos lanzamientos con datos gratuitos e indica si el modo sin conexión está por confirmar.
```

```text
Compara por mes los lanzamientos de RPG para PC de los próximos seis meses. Separa las fechas oficiales de las estimaciones. Antes de gastar puntos, dime el coste y espera mi aprobación.
```

Consultar el saldo y las definiciones de las métricas es gratis. Las investigaciones detalladas pueden consumir puntos. El modelo se factura aparte. Un dato ausente no equivale a cero.

[Ver la guía de MCP](https://game-z.com/doc/es-ES/mcp)

## Português

Descubra seu próximo jogo, compare concorrentes ou escolha uma janela de lançamento. A **Skill** orienta a pesquisa e o **MCP** dá acesso somente para leitura aos dados da sua assinatura do GAME-Z.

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

**Instalação guiada.** Requer Node.js 22.18 ou superior. A configuração automática do MCP e da Skill está disponível para um único cliente. Confira qual é com `npx @game-z/connect@latest --help` e use um dos comandos abaixo se for compatível. Para os demais, siga a configuração manual.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

Defina `GAMEZ_API_KEY` para o instalador e o cliente. A chave digitada no campo oculto fica salva em texto simples em um arquivo local. Nunca cole a chave no chat. Reinicie o cliente e abra uma nova conversa. Após a instalação guiada, verifique a conexão com este comando.

```sh
npx @game-z/connect@latest doctor --lang pt-BR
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

## Deutsch

Finde dein nächstes Spiel, vergleiche Konkurrenzprodukte oder plane einen Veröffentlichungstermin. Der **Skill** unterstützt die Recherche. Über **MCP** erhält dein KI-Assistent Lesezugriff auf die GAME-Z-Daten deines Abos.

### Verbindung einrichten

**MCP ist schon verbunden?** Wenn dein Client Agent Skills unterstützt, führe diesen Befehl aus und wähle deinen Client aus.

```sh
npx skills add game-z-com/skills --skill game-z
```

**Manuell verbinden.** Erstelle im Benutzermenü von GAME-Z unter API-Schlüssel einen Schlüssel. Trage in einem Client mit Remote-MCP über Streamable HTTP die folgende URL ein. Ersetze in den Anmeldeeinstellungen den Platzhalter durch deinen Schlüssel. Abfragen funktionieren auch ohne Skill.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

**Geführte Installation.** Du brauchst Node.js ab Version 22.18. Die automatische Einrichtung von MCP und Skill unterstützt derzeit einen Client. Prüfe mit `npx @game-z/connect@latest --help`, ob es deiner ist. Falls ja, wähle einen der beiden Befehle. Sonst nutze die manuelle Einrichtung.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

Setze `GAMEZ_API_KEY` für das Installationsprogramm und den Client. Verdeckte Eingaben werden lokal im Klartext gespeichert. Teile deinen Schlüssel nie im Chat. Starte den Client neu und öffne einen neuen Chat. Nach der geführten Installation kannst du die Verbindung so prüfen.

```sh
npx @game-z/connect@latest doctor --lang de-DE
```

### Drei Beispielfragen

```text
Wie viele GAME-Z-Punkte habe ich noch? Prüfe nur mein Guthaben.
```

```text
Ich spiele allein am PC. Empfiehl mir drei kommende Spiele anhand kostenloser Daten. Markiere Titel, bei denen der Offline-Modus noch unbestätigt ist.
```

```text
Wie viele PC-Rollenspiele erscheinen in den nächsten sechs Monaten pro Monat? Trenne bestätigte Termine von Schätzungen. Nenne mir vorab die Kosten und warte auf meine Zustimmung, bevor du Punkte ausgibst.
```

Guthaben und Kennzahlendefinitionen kannst du kostenlos abfragen. Für ausführliche Recherchen können Punkte anfallen. Modellkosten werden separat berechnet. Ein fehlender Wert ist keine Null.

[Zur MCP-Anleitung](https://game-z.com/doc/de-DE/mcp)

## Русский

Подберите игру, сравните конкурентов или выберите время для релиза. **Skill** подсказывает ИИ, как вести исследование. **MCP** даёт доступ только для чтения к данным GAME-Z в рамках вашей подписки.

### Выберите способ подключения

**MCP уже подключён?** Если ваш клиент поддерживает Agent Skills, выполните команду и выберите клиент.

```sh
npx skills add game-z-com/skills --skill game-z
```

**Ручная настройка.** Создайте ключ в разделе «Ключи API» в меню профиля GAME-Z. Добавьте указанный URL в клиент с поддержкой удалённого MCP через Streamable HTTP. В настройках авторизации замените текст в угловых скобках своим ключом. Запрашивать данные можно и без Skill.

```http
POST https://mcp.game-z.com/mcp
Authorization: Bearer <GAMEZ_API_KEY>
```

**Автоматическая установка.** Нужна версия Node.js 22.18 или новее. Установщик настраивает MCP и Skill только для одного клиента. Уточните его название командой `npx @game-z/connect@latest --help`. Если клиент подходит, выполните одну из команд ниже. Для других клиентов используйте ручную настройку.

```sh
npx @game-z/connect@latest
```

```sh
pnpm dlx @game-z/connect@latest
```

Задайте `GAMEZ_API_KEY` для установщика и клиента. Если ввести ключ в скрытом поле, он сохранится на устройстве в открытом виде. Не отправляйте ключ в чат. Перезапустите клиент и начните новый диалог. После автоматической установки проверьте подключение командой ниже.

```sh
npx @game-z/connect@latest doctor --lang ru-RU
```

### Три примера запросов

```text
Сколько баллов GAME-Z у меня осталось? Проверь только баланс.
```

```text
Я играю на ПК в одиночку. Предложи три игры, которые скоро выйдут, используя только бесплатные данные. Укажи, где игра без интернета пока не подтверждена.
```

```text
Сравни по месяцам число релизов RPG для ПК в ближайшие полгода. Отдели официальные даты от прогнозов. Перед списанием баллов назови стоимость и дождись моего согласия.
```

Проверка баланса и определения показателей бесплатны. Подробные исследования могут стоить баллов. Работа модели оплачивается отдельно. Отсутствие данных не означает нулевую оценку.

[Руководство по MCP](https://game-z.com/doc/ru-RU/mcp)
