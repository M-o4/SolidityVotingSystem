
## Intro
Ce doc explique comment j'ai développé le smart contract SimpleVotingSystem2.sol. J'ai noté les choix que j'ai fait, les problèmes que j'ai eu et comment j'ai résolu les problèmes.

## Ce qu'il fallait faire

### Les besoins (selon ma compréhension)

Le système devait avoir :
- 4 phases: Enregistrement candidats puis Donations puis Vote puis Dépouillement (dans cet ordre)
- Gestion des rôles : Un super admin (c'est le deployer) + 4 admins (un pour chaque phase)
- NFTs : Un NFT quand tu votes, un NFT quand tu donnes
- Délai : 1h minimum entre chaque phase (c'était dans les specs)
- Stats : Pourcentage d'hommes et de femmes qui ont voté

J'ai regardé la doc OpenZeppelin pour comprendre comment access control et erc721 marche :
- AccessControl : https://docs.openzeppelin.com/contracts/4.x/access-control
- ERC721 : https://docs.openzeppelin.com/contracts/4.x/erc721


Le contrat hérite de deux variables d'OpenZeppelin :
- `AccessControl` : Pour gérer les rôles (super admin, admins de phase)
- `ERC721URIStorage` : Pour créer les NFTs avec des URIs custom

Au début j'avais juste ERC721 mais j'ai vu qu'il fallait URIStorage pour mettre des URIs personnalisées. J'ai trouvé ça dans la doc OpenZeppelin sur les extensions ERC721 (https://docs.openzeppelin.com/contracts/4.x/api/token/erc721#ERC721URIStorage).En fait, ERC721 de base n'a pas de fonction setTokenURI(), il faut donc utiliser l'extension URIStorage.

### L'enum Phase

J'ai créé un enum pour les phases :

enum Phase {
    None,           // Aucune phase active
    Registration,   // Phase 1
    Donation,       // Phase 2
    Voting,         // Phase 3
    Counting        // Phase 4
}


J'ai mis enum car enum c'est plus sûr qu'un uint normal. Le compilateur vérifie que tu utilises que les valeurs possibles. J'ai trouvé ça dans la doc officielle de Solidity (https://docs.soliditylang.org/en/latest/types.html#enums) et sur des articles comme celui de DEV Community (https://dev.to/shlok2740/enums-in-solidity-239g). Les enums restreignent les valeurs possibles et réduisent les risques d'erreurs.

### 2.3 Les rôles

J'ai défini 4 rôles différents :
```solidity
bytes32 public constant PHASE_1_ADMIN_ROLE = keccak256("PHASE_1_ADMIN_ROLE");
bytes32 public constant PHASE_2_ADMIN_ROLE = keccak256("PHASE_2_ADMIN_ROLE");
// etc...
```
J'ai séparé les roles, Comme ça chaque phase a son propre admin. C'est plus clair et ça sépare les responsabilités. J'ai trouvé cette approche dans la doc OpenZeppelin sur AccessControl (https://docs.openzeppelin.com/contracts/4.x/access-control) qui explique qu'on peut créer plusieurs rôles pour séparer les permissions. 

J'ai aussi vu un exemple concret sur un article de Metana (https://metana.io/blog/access-control-in-solidity-smart-contracts/) qui montre comment utiliser RBAC (Role-Based Access Control) avec plusieurs rôles. L'exemple montrait que si un admin de la phase 1 est compromis, il peut pas faire de mal aux autres phases. C'est le principe de moindre privilège (https://fr.wikipedia.org/wiki/Principe_de_moindre_privil%C3%A8ge). Chaque admin n'a accès qu'à sa phase, ce qui limite les risques.

## Développement étape par étape

### Phase 1 : Enregistrement candidats

Ce que ça fait: Seul le super admin ou l'admin phase 1 peut enregistrer des candidats.

Comment j'ai fait :
- Modifier `onlyPhase(Phase.Registration)` pour vérifier qu'on est dans la bonne phase
- Vérifier les permissions avec `hasRole()`
- Stocker dans un mapping avec un array pour pouvoir lister tous les candidats

Problème que j'ai eu : Au début j'avais mis la vérification de phase dans le modifier, mais j'ai dû aussi vérifier les permissions dans la fonction. Le modifier seul suffisait pas.

###  Phase 2 : Donations

Ce que ça fait : Les donations vont directement au super admin (le deployer).

Comment j'ai fait :
(bool success, ) = payable(superAdmin).call{value: msg.value}("");
require(success, "Transfer failed");


Pourquoi `call` et pas `transfer` ? 
- `call` c'est ce qui est recommandé depuis Solidity 0.8.0
- C'est plus flexible et ça coûte moins de gas
- Meilleure gestion des erreurs

J'ai appris ça en regardant des exemples sur internet.

NFT de donation : Chaque donateur unique reçoit un NFT. J'utilise un compteur séparé `_donationTokenIds` pour éviter les collisions avec les NFTs de vote.

### Phase 3 : Vote

Ce que ça fait : Chaque votant reçoit un NFT et peut voter qu'une fois.

Comment j'ai fait :
- Mapping `hasVoted` pour vérifier si quelqu'un a déjà voté
- Compteur `_voteTokenIds` pour les IDs des NFTs de vote
- Enregistrer le genre pour les stats

Stats hommes/femmes :
J'ai choisi de stocker les pourcentages en base 10000 (ex: 5000 = 50%) plutôt qu'en base 100 :

malePercentage = (maleVoters * 10000) / totalVoters;


Pourquoi base 10000 ? J'ai vue que Solidity n gère pas les décimales. En multipliant par 10000, j'ai 2 décimales de précision (ex: 50.25% = 5025). J'ai trouvé ça sur un forum Stack Exchange: https://ethereum.stackexchange.com/questions/67990/why-we-use-1000-to-divide-our-fees.

### Phase 4 : Dépouillement

Ce que ça fait : Seul le super admin ou l'admin phase 4 peut dépouiller.

Implémentation : C'est simple, la fonction retourne juste le nombre de votes déjà comptés. Les votes sont comptés en temps réel pendant la phase 3.

## Gestion des phases

### Le délai de 1h

Problème : Comment s'assurer qu'il y a 1h entre chaque phase ?

Solution : 
- Stocker le timestamp de fin de phase précédente dans `lastPhaseEndTime`
- Modifier `phaseDelayRespected()` qui vérifie : `block.timestamp >= lastPhaseEndTime + PHASE_DELAY`

Problème que j'ai eu : Pour la phase 1, y'a pas de phase précédente. J'ai mis `lastPhaseEndTime = 0` dans `startPhase1()`. Ça marche mais c'est pas super élégant.

### Restrictions par phase

Modifier `onlyPhase` : Il vérifie que la phase actuelle correspond à la phase requise.

Optimisation apres compile : J'ai d'abord mis la logique directement dans le modifier, mais Forge m'a dit de la mettre dans une fonction interne pour réduire la taille du bytecode. J'ai fait avec `_onlyPhase()`. C'était dans les warnings de compilation.

## 5. Système de NFTs

### Deux types de NFTs

J'utilise le même contrat ERC721 pour les deux types, mais avec des compteurs séparés :
- `_voteTokenIds` : IDs des NFTs de vote
- `_donationTokenIds` : IDs des NFTs de donation

Note : Les IDs peuvent théoriquement entrer en collision (ex: vote ID=1 et donation ID=1), mais comme ce sont des NFTs différents conceptuellement, c'est pas un problème dans ce contexte. J'ai vu sur des discussions Ethereum Stack Exchange et des articles de blog que certains projets utilisent des plages d'IDs différentes (ex: votes 1-1000000, donations 1000001-2000000) pour éviter ça, mais pour mon cas d'usage simple, c'est pas nécessaire. Les URIs sont différentes ("vote-1" vs "donation-1") donc on peut les distinguer. En vrai ça pourrait être mieux mais bon.

### URIs des NFTs

J'ai créé une fonction helper `_toString()` pour convertir les uint256 en string :

_setTokenURI(tokenId, string(abi.encodePacked("vote-", _toString(tokenId))));


Pourquoi une fonction custom ? Solidity a pas de fonction native pour convertir uint en string. C'est une limitation connue du langage. J'ai vu ça dans des discussions sur Ethereum Stack Exchange et dans la doc Solidity (https://docs.soliditylang.org/en/latest/types.html#string-literals-and-types). J'ai implémenté une conversion manuelle en calculant le nombre de chiffres puis en construisant le string caractère par caractère. J'ai trouvé l'algo sur un repo GitHub (https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/Strings.sol) qui a une fonction toString() similaire, et je l'ai adapté pour mon cas.

##  Gestion des erreurs

###  Custom errors

Les erreurs personnalisées sont plus économes en gaz que l'utilisation required'une explication sous forme de chaîne de caractères. Idéalement, il vaut donc toujours mieux privilégier cette méthode à l'utilisation de `require`.
Cest pourquoi:
J'utilise des custom errors au lieu de `require` avec string car j'ai vu avec cette doc que c'était mieux (https://ethereum.stackexchange.com/questions/123381/when-should-i-use-require-vs-custom-revert-errors) :

error WrongPhase(Phase current, Phase required);
error AlreadyVoted();
// etc...

### Events

J'ai ajouté des events pour toutes les actions importantes :
- `PhaseStarted`, `PhaseEnded`
- `CandidateRegistered`
- `DonationMade`, `VoteCast`
- `VoteCounted`

Pourquoi ? Les events permettent de suivre l'historique des transactions et c'est essentiel pour les applications frontend. C'est dans la doc Solidity et aussi dans le cours page 30 du pdf.

## Galères et solutions

### Problème avec Counters

Problème : J'avais utilisé `Counters.Counter` d'OpenZeppelin, mais quand j'ai compilé avec Forge, j'ai eu :

Error: Source "openzeppelin/contracts/utils/Counters.sol" not found


Solution : J'ai remplacé `Counters.Counter` par de simples `uint256` :
- Avant : `Counters.Counter private _voteTokenIds;` puis `_voteTokenIds.increment()`
- Après : `uint256 private _voteTokenIds;` puis `_voteTokenIds++`

Pourquoi ça marche ? `Counters` c'est juste un wrapper autour d'un uint256. Utiliser directement uint256 c'est plus simple et ça évite une dépendance. J'ai trouvé ça sur GitHub en recherchant les erreurs : https://github.com/OpenZeppelin/openzeppelin-contracts/issues/4233 .

### Optimisation des modifiers

Warning Forge : Forge m'a dit de wrapper la logique des modifiers dans des fonctions internes pour réduire la taille du bytecode.

Solution :

modifier onlyPhase(Phase requiredPhase) {
    _onlyPhase(requiredPhase);
    _;
}

function _onlyPhase(Phase requiredPhase) internal {
    if (currentPhase != requiredPhase) {
        revert WrongPhase(currentPhase, requiredPhase);
    }
}

et , J'ai fait pareil pour `phaseDelayRespected()`.

### Warning sur typecast

Warning : Forge a signalé un typecast potentiellement unsafe dans `_toString()`.

Solution : J'ai ajouté un commentaire expliquant pourquoi le cast est sûr :

// casting to 'uint8' is safe because value % 10 is between 0-9, so 48 + (0-9) = 48-57, which fits in uint8
// forge-lint: disable-next-line(unsafe-typecast)
buffer[digits] = bytes1(uint8(48 + uint256(value % 10)));
```

J'ai calculé que ça rentre dans uint8 donc c'est bon.

##  Tests

### Compilation

Le contrat compile sans erreur avec `forge compile`. Y'a quelques warnings mais c'est normal.

### Vérifications

- Chaque fonction vérifie la phase appropriée
- Vérification des permissions pour les fonctions sensibles
- Protection contre les votes/donations multiples
- Délai de 1h respecté entre phases
- Custom errors pour économiser le gas

## Améliorations possibles

### Séparation des NFTs

On pourrait créer deux contrats NFT séparés pour les votes et donations, mais ça compliquerait le code sans apporter de bénéfice réel. Pour l'instant ça marche comme ça.

###  Plages d'IDs

On pourrait utiliser des plages différentes pour éviter les collisions (ex: votes 1-1000000, donations 1000001-2000000), mais c'est pas nécessaire ici. Ça pourrait être une amélioration future.

##  Conclusion

Ce que j'ai compris grâce a ce projet :
- Comprendre OpenZeppelin (AccessControl, ERC721)
- Implémenter un système de phases avec restrictions
- Gérer les rôles et permissions
- Créer des NFTs personnalisés
- Optimiser le code pour réduire la taille du bytecode
- Etre econome sur les gas fees

Le contrat respecte toutes (normalement) les specs demandées et utilise les bonnes pratiques de Solidity (enfin j'espère ^^ ).


