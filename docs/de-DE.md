# GAME-Z · Deutsch

Finde dein nächstes Spiel, vergleiche Konkurrenzprodukte oder plane einen Veröffentlichungstermin. Der **Skill** unterstützt die Recherche. Über **MCP** erhält dein KI-Assistent Lesezugriff auf die GAME-Z-Daten deines Abos.

### Geführte Installation

Node.js ≥ 22.18 · Setze `GAMEZ_API_KEY` im Terminal und im Client. Führe einen der beiden Befehle aus. Wird genau ein Client erkannt, wird er automatisch eingerichtet. Andernfalls wähle einen Client aus oder nutze `--client`.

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


Ein erneuter Aufruf aktualisiert unveränderte offizielle Skill-Dateien. Eigene Änderungen bleiben erhalten. Starte den Client neu, öffne einen neuen Chat und prüfe die Verbindung.

```sh
npx @game-z/connect@latest doctor --lang de-DE
```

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
