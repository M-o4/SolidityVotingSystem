# 🗳️ Solidity Voting System

Système de vote décentralisé sur Ethereum (testnet Sepolia), développé en **Solidity** avec **Foundry**.

Le contrat `SimpleVotingSystem2` organise une élection en **4 phases successives** avec une gestion des rôles fine et des **NFTs** distribués aux participants.

> 📖 **À lire : [EXPLICATION.MD](EXPLICATION.MD)** — le journal de développement complet du projet : les choix techniques, les problèmes rencontrés et comment je les ai résolus, avec les sources consultées.

## Fonctionnement

Le système suit 4 phases dans un ordre imposé, avec un délai minimum d'1 heure entre chaque phase :

1. **Enregistrement** des candidats
2. **Donations** aux candidats
3. **Vote**
4. **Dépouillement** des résultats

### Gestion des rôles (RBAC)

- Un **super admin** (le déployeur du contrat)
- **4 admins de phase**, un par phase — principe de moindre privilège : si un admin est compromis, il ne peut pas agir sur les autres phases
- Implémenté avec `AccessControl` d'OpenZeppelin

### NFTs

- Un NFT est minté pour chaque **vote** et pour chaque **donation** (`ERC721URIStorage` d'OpenZeppelin, avec URIs personnalisées)

### Statistiques

- Pourcentage de votants hommes/femmes calculé on-chain

## Stack technique

| Composant | Choix |
|---|---|
| Langage | Solidity |
| Framework | Foundry (Forge, Anvil, Cast) |
| Bibliothèques | OpenZeppelin (AccessControl, ERC721URIStorage) |
| Réseau | Sepolia (testnet Ethereum) |

## Utilisation

```bash
# Installer les dépendances (submodules)
git submodule update --init --recursive

# Compiler
forge build

# Lancer les tests
forge test

# Déployer sur Sepolia
cp .env.example .env   # puis renseigner vos propres clés
forge script script/Deploy.s.sol --rpc-url $SEPOLIA_RPC_URL --broadcast
```

⚠️ Ne commitez jamais votre fichier `.env` : il contient votre clé privée.
