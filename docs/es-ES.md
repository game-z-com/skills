# GAME-Z · Español

Encuentra tu próximo juego, compara títulos rivales o elige una fecha de lanzamiento. La **Skill** orienta la investigación y **MCP** permite consultar en modo de solo lectura los datos de GAME-Z incluidos en tu suscripción.

### Instalación guiada

Node.js ≥ 22.18 · Define `GAMEZ_API_KEY` en el terminal y en el cliente. Ejecuta uno de los comandos. Si se detecta un solo cliente, se configura automáticamente. En otros casos, elige uno o usa `--client`.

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


Vuelve a ejecutar el instalador para actualizar la Skill oficial sin sobrescribir cambios locales. Reinicia el cliente, abre un chat nuevo y comprueba la conexión.

```sh
npx @game-z/connect@latest doctor --lang es-ES
```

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
