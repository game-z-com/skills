# GAME-Z · 한국어

AI와 함께 다음에 즐길 게임을 찾고, 경쟁작을 비교하고, 출시 시기를 검토하세요. **Skill**은 조사 방법을 안내하고 **MCP**는 구독 범위에 포함된 GAME-Z 데이터를 읽기 전용으로 제공합니다.

### 자동 설정

Node.js ≥ 22.18 · 터미널과 클라이언트에 `GAMEZ_API_KEY`를 설정하고 아래 명령 중 하나를 실행하세요. 감지된 클라이언트가 하나면 자동으로 설정됩니다. 그 외에는 목록에서 선택하거나 `--client`로 지정하세요.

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


다시 실행하면 수정하지 않은 공식 Skill이 업데이트됩니다. 직접 수정한 파일은 덮어쓰지 않습니다. 클라이언트를 다시 시작하고 새 대화에서 연결을 확인하세요.

```sh
npx @game-z/connect@latest doctor --lang ko-KR
```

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
