## ✨ Configuration ESLint, Prettier & VSCode (Norug.fun)

Ce guide explique comment configurer et utiliser **ESLint**, **Prettier** et les extensions **VSCode** dans le projet `norug.fun` pour assurer une base de code propre et uniforme.

---

## 📅 Table des matières

1. [[Introduction](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#introduction)](#introduction)
2. [[Prérequis](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#pr%C3%A9requis)](#prérequis)
3. [[Scripts disponibles](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#scripts-disponibles)](#scripts-disponibles)
4. [[Utilisation de ESLint](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#utilisation-de-eslint)](#utilisation-de-eslint)
5. [[Utilisation de Prettier](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#utilisation-de-prettier)](#utilisation-de-prettier)
6. [[Configuration VSCode recommandée](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#configuration-vscode-recommand%C3%A9e)](#configuration-vscode-recommandée)
7. [[Notes importantes](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#notes-importantes)](#notes-importantes)

---

## ✨ Introduction

Nous utilisons ESLint et Prettier pour garantir la qualité du code et maintenir une cohérence stylistique sur tout le projet frontend. Les configurations personnalisées sont définies dans les fichiers de config `eslint` et `prettier` du projet.

---

## ⚖️ Prérequis

* Node.js 18+
* VSCode (fortement recommandé)
* Extensions recommandées (voir [[Configuration VSCode recommandée](https://chatgpt.com/c/682f0424-2004-8001-9283-256454cebb96#configuration-vscode-recommand%C3%A9e)](#configuration-vscode-recommandée))

---

## 📄 Scripts disponibles

Dans le fichier `package.json`, les scripts suivants sont disponibles :

```json
"scripts": {
  "lint": "next lint",
  "lint:fix": "next lint --fix",
  "format": "prettier --write \"**/*.{ts,tsx,js,jsx,json,md}\"",
  "format:check": "prettier --check \"**/*.{ts,tsx,js,jsx,json,md}\""
}
```

---

## ⚡ Utilisation de ESLint

### 1. Vérifier les erreurs et warnings

```bash
npm run lint
```

* Affiche toutes les **erreurs** et **avertissements** (warnings) dans le code.
* Les erreurs doivent être corrigées avant de pousser une PR.
* Les warnings de type `console.log` sont affichés mais **ne sont pas corrigés automatiquement**.

### 2. Corriger automatiquement les erreurs simples

```bash
npm run lint:fix
```

* Tente de corriger les erreurs automatiquement.
* Les `console.log` et autres patterns non autofixables doivent être modifiés manuellement.

---

## 📏 Utilisation de Prettier

### 1. Formater automatiquement le code

```bash
npm run format
```

* Applique les règles Prettier à tous les fichiers `.ts`, `.tsx`, `.js`, `.jsx`, `.json`, `.md`.

### 2. Vérifier si le code est bien formaté

```bash
npm run format:check
```

* Utilisé dans la CI pour bloquer les PRs avec du code mal formaté.

---

## 🔧 Configuration VSCode recommandée

### 1. Extensions

* [[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [[Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

### 2. Fichier `.vscode/settings.json`

Ajoutez ceci dans `.vscode/settings.json` :

```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll": true,
    "source.fixAll.eslint": true
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  "prettier.enable": true
}
```

---

## 📝 Notes importantes

* Les erreurs ESLint doivent être corrigées avant chaque push.
* Les `console.log` sont considérés comme des warnings : ils **n’empêchent pas** les builds mais seront signalés.
* La CI vérifiera automatiquement le lint et le format dans les PRs (issue #198).

---

> Pour toute question, consultez l'équipe de développement ou ouvrez une issue.
>
> PR liée : #196 – Configuration ESLint & Prettier