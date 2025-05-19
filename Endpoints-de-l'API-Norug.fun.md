## Table des matières

1. [Introduction](#introduction)
2. [Authentification](#authentification)
3. [Endpoints Epoch](#endpoints-epoch)
4. [Endpoints Cron](#endpoints-cron)
5. [Endpoints ProgramConfig](#endpoints-programconfig)
6. [Endpoints Treasury](#endpoints-treasury)
7. [Endpoints Proposal](#endpoints-proposal)

## Introduction

Ce document présente tous les endpoints disponibles dans l'API Norug.fun. Pour chaque endpoint, vous trouverez une description détaillée, des exemples d'utilisation et des explications sur les résultats possibles.

## Authentification

La plupart des endpoints nécessitent une authentification via un token Bearer dans l'en-tête HTTP :

```
Authorization: Bearer votre_token_secret
```

Sans ce token, vous recevrez une erreur 401 (Non autorisé).

## Endpoints Epoch

### GET /api/epoch/create

Crée une nouvelle époque d'une durée de 24 heures.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/epoch/create" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Nouvelle époque créée avec succès",
  "epoch": {
    "id": "1711031245",
    "startTime": "2024-03-21T12:00:45.000Z",
    "endTime": "2024-03-22T12:00:45.000Z",
    "duration": 1440,
    "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Exemple de réponse en cas d'échec** :
```json
{
  "success": false,
  "message": "Erreur lors de la création de l'époque",
  "error": "Programme non initialisé",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `message` : description du résultat
- `epoch` : informations sur l'époque créée
  - `id` : identifiant unique de l'époque
  - `startTime` : date et heure de début (format ISO)
  - `endTime` : date et heure de fin (format ISO)
  - `duration` : durée en minutes (1440 = 24h)
  - `signature` : signature de la transaction Solana

### GET /api/epoch/create2min

Crée une nouvelle époque d'une durée de 2 minutes (utile pour les tests).

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/epoch/create2min" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Nouvelle époque créée avec succès",
  "epoch": {
    "id": "1711031245",
    "startTime": "2024-03-21T12:00:45.000Z",
    "endTime": "2024-03-21T12:02:45.000Z",
    "duration": 2,
    "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Note** : Cet endpoint est particulièrement utile pour tester le cycle de vie complet d'une époque sans attendre 24 heures.

### GET /api/epoch/create48h

Crée une nouvelle époque d'une durée de 48 heures.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/epoch/create48h" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Nouvelle époque créée avec succès",
  "epoch": {
    "id": "1711031245",
    "startTime": "2024-03-21T12:00:45.000Z",
    "endTime": "2024-03-23T12:00:45.000Z",
    "duration": 2880,
    "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

### GET /api/epoch/close-all

Ferme toutes les époques actives.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/epoch/close-all" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Fermeture terminée. 2 époque(s) fermée(s), 0 erreur(s).",
  "closedEpochs": [
    {
      "id": "1711031245",
      "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ",
      "status": "closed"
    },
    {
      "id": "1711027645",
      "signature": "3aMN1r2rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQkLM",
      "status": "closed"
    }
  ],
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Exemple de réponse quand aucune époque n'est à fermer** :
```json
{
  "success": true,
  "message": "Aucune époque active à fermer",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `message` : résumé des opérations effectuées
- `closedEpochs` : liste des époques fermées avec leurs identifiants et signatures
- Si aucune époque active n'est trouvée, le message l'indiquera

## Endpoints Cron

### GET /api/cron/epoch-scheduler

Vérifie, ferme les époques terminées et crée automatiquement une nouvelle époque si nécessaire.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/cron/epoch-scheduler" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "details": {
    "epochsChecked": 3,
    "epochsToClose": 2,
    "epochsClosed": 2,
    "errors": [],
    "activeEpochsCount": 1
  },
  "epochs": [
    {
      "publicKey": "D9vn7o9pSEqGjCmUNJ5ZAr8CasJfZZitYDPEFRXRtid",
      "epochId": "1711031245",
      "startTime": "2024-03-21T12:00:45.000Z",
      "endTime": "2024-03-22T12:00:45.000Z",
      "status": "active",
      "processed": false,
      "needsClosing": false,
      "timeRemaining": "1440 minutes"
    }
  ],
  "newEpochCreated": {
    "success": true,
    "epochId": "1711117645",
    "signature": "3aMN1r2rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQkLM"
  },
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Exemple de réponse en cas d'échec** :
```json
{
  "success": false,
  "error": "Erreur lors de la vérification des époques: Programme non initialisé",
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `details` : statistiques sur les opérations effectuées
  - `epochsChecked` : nombre d'époques vérifiées
  - `epochsToClose` : nombre d'époques qui devaient être fermées
  - `epochsClosed` : nombre d'époques effectivement fermées
  - `errors` : erreurs éventuelles lors des opérations
  - `activeEpochsCount` : nombre d'époques actives après opérations
- `epochs` : liste des époques actives uniquement
- `newEpochCreated` : informations sur la nouvelle époque créée (si applicable)

**Note** : Cet endpoint est généralement appelé par un cron job pour maintenir le cycle des époques.

### GET /api/cron/crank

Effectue le "cranking" des instructions Solana en attente.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/cron/crank" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "details": {
    "instructionsProcessed": 5,
    "errors": []
  },
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `details` : statistiques sur les opérations effectuées
  - `instructionsProcessed` : nombre d'instructions traitées
  - `errors` : erreurs éventuelles lors du traitement

## Endpoints ProgramConfig

### GET /api/programconfig/info

Récupère les informations de configuration du programme Solana.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/programconfig/info" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "config": {
    "publicKey": "Fg6PaFpoGXkYsidMpWTK6W2BeZ7FEfcYkg476zPFsLnS",
    "authority": "HXtBm8XZbxaTt41uqaKhwUAa6Z1aPyvJdsZVENiWsetg",
    "treasury": "BQduNyehDSyAYcxsWgHLGfgLK4RM9qaWCXmZCG2NYM48",
    "epochManagement": "2y1LF4yJBanrAGZmPQBgf9DFCkEJp3z6KURDwNz9jfks",
    "paused": false,
    "treasuryBalanceUpdated": "2024-03-20T14:30:22.000Z"
  },
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Exemple de réponse en cas d'échec** :
```json
{
  "success": false,
  "error": "Configuration non trouvée",
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `config` : informations de configuration du programme
  - `publicKey` : adresse publique de la configuration
  - `authority` : adresse de l'autorité du programme
  - `treasury` : adresse du trésor
  - `epochManagement` : adresse de gestion des époques
  - `paused` : indique si le programme est en pause
  - `treasuryBalanceUpdated` : date de la dernière mise à jour du solde du trésor

### GET /api/programconfig/keyinfo

Récupère les informations sur les clés administrateur.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/programconfig/keyinfo" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "info": {
    "adminPublicKey": "HXtBm8XZbxaTt41uqaKhwUAa6Z1aPyvJdsZVENiWsetg",
    "balance": 1.5,
    "isAuthority": true
  },
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `info` : informations sur les clés administrateur
  - `adminPublicKey` : adresse publique de l'administrateur
  - `balance` : solde en SOL du compte administrateur
  - `isAuthority` : indique si cette clé est l'autorité du programme

### POST /api/programconfig/initialize

Initialise la configuration du programme Solana.

**Méthode** : POST  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X POST "http://localhost:3000/api/programconfig/initialize" \
  -H "Authorization: Bearer votre_token" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Configuration initialisée avec succès",
  "config": {
    "publicKey": "Fg6PaFpoGXkYsidMpWTK6W2BeZ7FEfcYkg476zPFsLnS",
    "authority": "HXtBm8XZbxaTt41uqaKhwUAa6Z1aPyvJdsZVENiWsetg",
    "treasury": "BQduNyehDSyAYcxsWgHLGfgLK4RM9qaWCXmZCG2NYM48",
    "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `message` : description du résultat
- `config` : informations sur la configuration créée
  - `publicKey` : adresse publique de la configuration
  - `authority` : adresse de l'autorité du programme
  - `treasury` : adresse du trésor
  - `signature` : signature de la transaction Solana

**Attention** : Cette opération ne doit être effectuée qu'une seule fois lors de l'initialisation du programme. Une tentative d'initialisation sur une configuration existante échouera.

## Endpoints Treasury

### GET /api/treasury/balance

Récupère le solde du trésor.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/treasury/balance" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "treasury": {
    "address": "BQduNyehDSyAYcxsWgHLK4RM9qaWCXmZCG2NYM48",
    "balance": 10.5,
    "lastUpdated": "2024-03-21T12:00:45.000Z"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `treasury` : informations sur le trésor
  - `address` : adresse publique du trésor
  - `balance` : solde en SOL
  - `lastUpdated` : date de la dernière mise à jour du solde

### POST /api/treasury/initialize

Initialise le trésor du programme.

**Méthode** : POST  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X POST "http://localhost:3000/api/treasury/initialize" \
  -H "Authorization: Bearer votre_token" \
  -H "Content-Type: application/json" \
  -d '{}'
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Trésor initialisé avec succès",
  "treasury": {
    "address": "BQduNyehDSyAYcxsWgHLK4RM9qaWCXmZCG2NYM48",
    "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `message` : description du résultat
- `treasury` : informations sur le trésor créé
  - `address` : adresse publique du trésor
  - `signature` : signature de la transaction Solana

**Attention** : Cette opération ne doit être effectuée qu'une seule fois lors de l'initialisation du programme, généralement après l'initialisation de la configuration.

## Endpoints Proposal

### POST /api/proposal/create

Crée une nouvelle proposition de vote.

**Méthode** : POST  
**Authentification** : Bearer Token requis

**Corps de la requête** :
```json
{
  "title": "Augmenter le budget marketing",
  "description": "Cette proposition vise à augmenter le budget marketing de 10%",
  "options": ["Pour", "Contre", "Abstention"]
}
```

**Exemple de requête** :
```bash
curl -X POST "http://localhost:3000/api/proposal/create" \
  -H "Authorization: Bearer votre_token" \
  -H "Content-Type: application/json" \
  -d '{"title": "Augmenter le budget marketing", "description": "Cette proposition vise à augmenter le budget marketing de 10%", "options": ["Pour", "Contre", "Abstention"]}'
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "message": "Proposition créée avec succès",
  "proposal": {
    "id": "prop_1711031245",
    "title": "Augmenter le budget marketing",
    "description": "Cette proposition vise à augmenter le budget marketing de 10%",
    "options": ["Pour", "Contre", "Abstention"],
    "createdAt": "2024-03-21T12:00:45.000Z",
    "signature": "5KMN2r1rLFvUH7JrQqWZv8TdorS9X2PQ6JYJjG8HnYHZ6Z2fGnjbF3DvhMQd1kthj9mFY6xYLbsh6VJpuFmHQmZZ"
  },
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Exemple de réponse en cas d'échec** :
```json
{
  "success": false,
  "message": "Erreur lors de la création de la proposition",
  "error": "Les options de vote sont obligatoires",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `message` : description du résultat
- `proposal` : informations sur la proposition créée
  - `id` : identifiant unique de la proposition
  - `title` : titre de la proposition
  - `description` : description détaillée
  - `options` : options de vote disponibles
  - `createdAt` : date de création
  - `signature` : signature de la transaction Solana

### GET /api/proposal/list

Récupère la liste des propositions.

**Méthode** : GET  
**Authentification** : Bearer Token requis

**Exemple de requête** :
```bash
curl -X GET "http://localhost:3000/api/proposal/list" \
  -H "Authorization: Bearer votre_token"
```

**Exemple de réponse réussie** :
```json
{
  "success": true,
  "proposals": [
    {
      "id": "prop_1711031245",
      "title": "Augmenter le budget marketing",
      "description": "Cette proposition vise à augmenter le budget marketing de 10%",
      "status": "active",
      "options": ["Pour", "Contre", "Abstention"],
      "votes": {
        "Pour": 5,
        "Contre": 2,
        "Abstention": 1
      },
      "createdAt": "2024-03-21T12:00:45.000Z"
    },
    {
      "id": "prop_1711027645",
      "title": "Changement de logo",
      "description": "Proposition pour changer le logo de l'entreprise",
      "status": "closed",
      "options": ["Approuver", "Rejeter"],
      "votes": {
        "Approuver": 7,
        "Rejeter": 3
      },
      "createdAt": "2024-03-21T11:00:45.000Z",
      "closedAt": "2024-03-22T11:00:45.000Z",
      "result": "Approuver"
    }
  ],
  "timestamp": "2024-03-21T12:00:45.000Z",
  "requestId": "a1b2c3d4-e5f6-g7h8-i9j0"
}
```

**Explication** :
- `success` : indique si l'opération a réussi
- `proposals` : liste des propositions
  - Chaque proposition contient ses détails, son statut et les votes actuels
  - `status` : état de la proposition (active/closed)
  - `votes` : décompte des votes pour chaque option
  - `result` : résultat final (pour les propositions fermées)

## Conseils d'utilisation

1. **Authentification** : Assurez-vous d'inclure le token Bearer dans toutes vos requêtes.

2. **Cycle des époques** :
   - Créez une époque avec `/api/epoch/create`
   - Utilisez `/api/cron/epoch-scheduler` pour gérer automatiquement le cycle des époques

3. **Initialisation** : Pour un nouveau déploiement, suivez cet ordre :
   - Initialisez la configuration avec `/api/programconfig/initialize`
   - Initialisez le trésor avec `/api/treasury/initialize`
   - Créez une première époque avec `/api/epoch/create`

4. **Tests** : Utilisez `/api/epoch/create2min` pour tester rapidement le cycle des époques.

5. **Surveillance** : Consultez les logs du serveur pour obtenir des informations détaillées sur les opérations effectuées.

6. **Erreurs courantes** :
   - `401 Non autorisé` : Vérifiez votre token d'authentification
   - `Programme non initialisé` : Suivez la séquence d'initialisation
   - `Le wallet admin n'a pas assez de fonds` : Ajoutez des SOL au wallet administrateur

Ce wiki vous permettra de comprendre et d'utiliser efficacement tous les endpoints de l'API Norug.fun. Pour toute question supplémentaire, consultez la documentation technique ou contactez l'équipe de développement.
