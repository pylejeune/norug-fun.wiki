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
    "message": "Informations du ProgramConfig récupérées avec succès.",
    "programConfig": {
        "address": "HJcKZ1MLym1Du6NUd1LWh8EYNnaHv93tXtrvyAM4yCb3",
        "adminAuthority": "5pbFspKtmXkDWdoyJrPgqfVmphcVDtkrTN7GV4TTB6tM",
        "programId": "3HBzNutk8DrRfffCS74S55adJAjgY8NHrWXgRtABaSbF",
        "exists": true
    },
    "timestamp": "2025-05-19T07:02:14.899Z",
    "environment": "development",
    "requestId": "9249f906-329f-4e67-b6e7-1ebf9aca3d4e"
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
    "message": "Informations des clés pour ProgramConfig",
    "programConfig": {
        "exists": true,
        "address": "HJcKZ1MLym1Du6NUd1LWh8EYNnaHv93tXtrvyAM4yCb3",
        "currentAdmin": "5pbFspKtmXkDWdoyJrPgqfVmphcVDtkrTN7GV4TTB6tM"
    },
    "keypairs": {
        "adminKeypair": {
            "publicKey": "5pbFspKtmXkDWdoyJrPgqfVmphcVDtkrTN7GV4TTB6tM",
            "isCurrentAdmin": true,
            "source": "getAdminKeypair()",
            "variableEnv": "ADMIN_SEED_BASE64"
        },
        "programConfigKeypair": {
            "publicKey": "5pbFspKtmXkDWdoyJrPgqfVmphcVDtkrTN7GV4TTB6tM",
            "isCurrentAdmin": true,
            "source": "getAdminKeypairProgramConfig()",
            "variableEnv": "ADMIN_PROGRAMCONFIG_SEED_BASE64"
        }
    },
    "instructions": {
        "message": "Pour mettre à jour le ProgramConfig, vous devez utiliser la clé qui est actuellement définie comme admin.",
        "action": "Utilisez la clé correspondant à l'admin actuel indiqué ci-dessus."
    },
    "timestamp": "2025-05-19T07:03:35.399Z",
    "environment": "development",
    "requestId": "9fd5f3f8-e635-423f-b4ee-67e06ce4c3e2"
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
    "message": "Le ProgramConfig est déjà initialisé.",
    "programConfig": {
        "address": "HJcKZ1MLym1Du6NUd1LWh8EYNnaHv93tXtrvyAM4yCb3",
        "adminAuthority": "5pbFspKtmXkDWdoyJrPgqfVmphcVDtkrTN7GV4TTB6tM",
        "programId": "3HBzNutk8DrRfffCS74S55adJAjgY8NHrWXgRtABaSbF"
    },
    "timestamp": "2025-05-19T07:04:00.878Z",
    "environment": "development",
    "requestId": "18c14c5a-36dc-48a9-bae5-db3f551e6750"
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
    "balance": {
        "message": "Treasury existante et accessible",
        "treasuryPdaBalance": 0.02773108,
        "subAccounts": {
            "marketing": 0.0001005,
            "team": 0.000402,
            "operations": 0.02505025,
            "investments": 0.0004422,
            "crank": 0.00001005,
            "total": 0.026005
        },
        "address": "3hegzJY679vDK3ssU4kUeC8FXLdgsJnwsma2UapEMhcW",
        "authority": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
        "RPC_ENDPOINT": "http://localhost:8899"
    },
    "timestamp": "2025-05-19T06:46:16.855Z",
    "environment": "development",
    "requestId": "b888ee73-e438-4105-9bc9-b8cfeb064202"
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
    "message": "La treasury est déjà initialisée.",
    "treasuryPdaBalance": 0.02773108,
    "subAccounts": {
        "marketing": 0.0001005,
        "team": 0.000402,
        "operations": 0.02505025,
        "investments": 0.0004422,
        "crank": 0.00001005,
        "total": 0.026005
    },
    "address": "3hegzJY679vDK3ssU4kUeC8FXLdgsJnwsma2UapEMhcW",
    "authority": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
    "RPC_ENDPOINT": "http://localhost:8899",
    "timestamp": "2025-05-19T07:04:49.168Z",
    "environment": "development",
    "requestId": "81eee659-0b90-4751-86ea-a69535623663"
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
    "proposal": {
        "transactionId": "sfLSVf8Bc7tvXWK2F82eVqmEtsq6p9h6SpfnHG9oqWhDsUfnyT5m3XWX5hovwzVpK5U6m3nMnGK6QsZaQ7usJRi",
        "proposalAddress": "3AFzh9ugGVeAm4YTyh9FXqgHK4YdiMYdE66fQQ4pdfP3",
        "proposalDetails": {
            "tokenName": "Unique Coin 9cd5c980",
            "tokenSymbol": "NORUG",
            "creator": "5pbFspKtmXkDWdoyJrPgqfVmphcVDtkrTN7GV4TTB6tM",
            "epochId": "1747636120",
            "totalSupply": "1000000",
            "creatorAllocation": 5,
            "supporterAllocation": 48,
            "status": "active",
            "creationTimestamp": "1747638338",
            "lockupPeriod": "86400"
        }
    },
    "timestamp": "2025-05-19T07:05:53.397Z",
    "environment": "development",
    "requestId": "e528dd15-4e21-4d7f-916a-593b160f34bb"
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
    "proposals": [
        {
            "publicKey": "7w28btAySRHpnRpoYgKqNGzPuHwqLZbRck3zm2YzECK1",
            "tokenName": "Unique Fund 5f3c104c",
            "tokenSymbol": "NORUG",
            "creator": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
            "epochId": "1747627150",
            "totalSupply": "1000000",
            "creatorAllocation": 5,
            "status": "validated",
            "creationTimestamp": "1747629451"
        },
        {
            "publicKey": "8737CkcZQJje7TQbStjTA2xN317K4vnTyVBSozPCWTBQ",
            "tokenName": "Visionary Asset 4c330eef",
            "tokenSymbol": "NORUG",
            "creator": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
            "epochId": "1747627150",
            "totalSupply": "1000000",
            "creatorAllocation": 5,
            "status": "validated",
            "creationTimestamp": "1747633692"
        },
        {
            "publicKey": "8XLcudZJhSeMzkfULmhpwLVDjNvDGa7xY6MwDWhjnkZc",
            "tokenName": "Visionary Coin ed9ca19a",
            "tokenSymbol": "NORUG",
            "creator": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
            "epochId": "1747627150",
            "totalSupply": "1000000",
            "creatorAllocation": 5,
            "status": "validated",
            "creationTimestamp": "1747630162"
        },
        {
            "publicKey": "J3sNP4MRSW8e2MNjysxaFFRZMiKXj1oL2Y9JKC7q6Gt5",
            "tokenName": "Innovative Coin 51b6cd42",
            "tokenSymbol": "NORUG",
            "creator": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
            "epochId": "1747635131",
            "totalSupply": "1000000",
            "creatorAllocation": 5,
            "status": "active",
            "creationTimestamp": "1747635158"
        },
        {
            "publicKey": "JCxKJJ349Ws3HhuLjfkp3Bc11Eitd2Cs3juzgZQQZ6Ag",
            "tokenName": "Unique Project 9c98cfcd",
            "tokenSymbol": "NORUG",
            "creator": "9C6hybhQ6Aycep9jaUnP6uL9ZYvDjUp1aSkFWPUFJtpj",
            "epochId": "1747635131",
            "totalSupply": "1000000",
            "creatorAllocation": 5,
            "status": "active",
            "creationTimestamp": "1747635181"
        }
    ],
    "timestamp": "2025-05-19T06:26:43.177Z",
    "environment": "development",
    "requestId": "53963b5b-e415-457a-bd3c-0c10c1195761"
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
