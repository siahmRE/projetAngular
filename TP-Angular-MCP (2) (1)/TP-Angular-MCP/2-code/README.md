# Angular Signal Forms × MCP

Générateur de prompts destinés à un assistant IA connecté au serveur MCP d’Angular.
L’application ne contacte aucune IA : elle prépare le texte que l’utilisateur copie.

## Lancement
    npx ng serve      # http://localhost:4200
    npx ng build      # version de production : dist/tp-signal-mcp/browser

## Notions utilisées
- `signal()` : données du formulaire
- `form()` : Signal Forms et validation
- `computed()` : prompt généré en direct
- `.vscode/mcp.json` : serveur MCP Angular pour VS Code
