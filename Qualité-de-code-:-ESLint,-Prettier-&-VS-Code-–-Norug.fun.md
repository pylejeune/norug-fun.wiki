## Table des matières

1. [[Introduction](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#introduction)](#introduction)
2. [[Installation des dépendances](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#installation-des-d%C3%A9pendances)](#installation-des-dépendances)
3. [[Scripts disponibles](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#scripts-disponibles)](#scripts-disponibles)
4. [[Configuration ESLint](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#configuration-eslint)](#configuration-eslint)
5. [[Configuration Prettier](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#configuration-prettier)](#configuration-prettier)
6. [Configuration VSCode (`settings.json`)](#configuration-vscode-settingsjson)
7. [[Bonnes pratiques](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#bonnes-pratiques)](#bonnes-pratiques)

---

## Introduction

Ce document explique comment configurer et utiliser ESLint, Prettier et VSCode dans un projet Next.js afin d'assurer une qualité de code homogène et automatique.

---

## Installation des dépendances

Les dépendances suivantes sont définies dans le `package.json` :

### Dépendances de développement

```json
"eslint": "^8.56.0",
"eslint-config-next": "^14.0.4",
"eslint-config-prettier": "^9.1.0",
"eslint-plugin-prettier": "^5.1.2",
"prettier": "^3.1.1"
```

Installe-les avec :

```bash
npm install
```

---

## Scripts disponibles

```json
"scripts": {
  "lint": "next lint",
  "lint:fix": "next lint --fix",
  "format": "npx prettier --write \"**/*.{ts,tsx,js,jsx,json,md}\" --ignore-path .prettierignore",
  "format:check": "npx prettier --check \"**/*.{ts,tsx,js,jsx,json,md}\" --ignore-path .prettierignore"
}
```

* `npm run lint` : Affiche les erreurs et avertissements ESLint
* `npm run lint:fix` : Corrige automatiquement les erreurs (⚠️ certains avertissements comme `console.log` restent)
* `npm run format` : Applique les règles Prettier sur tout le code
* `npm run format:check` : Vérifie sans modifier

---

## Configuration ESLint

ESLint vérifie la qualité et les erreurs potentielles du code. La configuration inclut :

* Détection de code mort (imports non utilisés)
* Vérification de la syntaxe TypeScript et JSX
* Intégration avec Prettier pour éviter les conflits de formatage

⚠️ Les `console.log` sont marqués en avertissement mais ne sont **pas corrigés automatiquement**.

---

## Configuration Prettier

Fichier `.prettierrc.json` :

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": false,
  "tabWidth": 2,
  "useTabs": false,
  "printWidth": 80,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "auto",
  "overrides": [
    {
      "files": ["**/components/ui/**/*"],
      "options": {
        "parser": "typescript",
        "semi": false,
        "singleQuote": true,
        "printWidth": 120
      }
    }
  ]
}
```

### Explications :

* `semi: true` : ajoute un `;` en fin de ligne
* `singleQuote: false` : utilise des ""
* `trailingComma: es5` : ajoute une virgule après le dernier élément d’un objet/tableau (si possible)
* `printWidth: 80` : limite la largeur des lignes à 80 caractères (120 pour `/components/ui/`)

---

## Configuration VSCode (`settings.json`)

```json
{
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "files.autoSave": "onFocusChange",
  "editor.renderWhitespace": "all",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "always",
    "source.addMissingImports.ts": "always",
    "source.removeUnusedImports": "always",
    "source.organizeImports": "always"
  },
  "typescript.updateImportsOnFileMove.enabled": "always",
  "javascript.updateImportsOnFileMove.enabled": "always",
  "typescript.inlayHints.variableTypes.enabled": true,
  "typescript.inlayHints.parameterNames.enabled": "all",

  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
  },
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },

  "files.associations": {
    "**/components/ui/**/*.tsx": "typescriptreact",
    "**/components/ui/**/*.ts": "typescript"
  },

  "[typescript][shadcn]": {
    "editor.formatOnSave": false,
    "editor.codeActionsOnSave": {
      "source.fixAll.eslint": "never",
      "source.removeUnusedImports": "never",
      "source.organizeImports": "never"
    }
  }
}
```

### Points clés :

* Sauvegarde auto dès que le focus change
* Formatage automatique avec Prettier
* Correction ESLint automatique à l'enregistrement
* Organisation des imports TypeScript/Javascript
* Exceptions configurables (comme pour shadcn ou certains composants UI)

---

## Bonnes pratiques

* Toujours exécuter `npm run lint` et `npm run format` avant de valider du code
* Supprimer les `console.log` inutiles (non corrigés automatiquement)
* Organiser et nettoyer les imports automatiquement grâce à la config VSCode
* Garder des fichiers `.prettierignore` et `.eslintignore` à jour pour exclure les fichiers temporaires ou de build (ex: `.next/`, `node_modules/`, etc.)