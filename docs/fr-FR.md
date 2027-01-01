# GAME-Z · Français

Trouvez votre prochain jeu, comparez des titres concurrents ou choisissez une période de lancement. Le **Skill** guide la recherche. **MCP** donne à votre assistant un accès en lecture seule aux données GAME-Z incluses dans votre abonnement.

### Installation guidée

Node.js ≥ 22.18 · Définissez `GAMEZ_API_KEY` dans le terminal et le client. Exécutez une des deux commandes. Si un seul client est détecté, il est configuré automatiquement. Sinon, sélectionnez le client ou précisez son identifiant avec `--client`.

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


Relancez le programme pour mettre à jour les fichiers officiels du Skill restés intacts. Vos modifications sont préservées. Redémarrez le client, ouvrez une nouvelle conversation et vérifiez la connexion.

```sh
npx @game-z/connect@latest doctor --lang fr-FR
```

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
