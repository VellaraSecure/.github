# VELLARA

**Couche de sécurité non-custodiale pour les trésoreries [Safe](https://safe.global).**
VELLARA empêche qu'une signature aveugle vide un coffre, permet de le geler en urgence, et prépare
la reprise de contrôle face aux attaques post-quantiques — sans jamais détenir les fonds.

> *Non-custodial security layer for Safe treasuries: on-chain guardrails against blind signing,
> emergency freeze, post-quantum recovery and a guaranteed unilateral exit for the client.*

---

### Le problème

Les plus grosses pertes récentes de trésoreries multisig ne viennent pas d'une clé cassée, mais
d'**owners légitimes qui signent une transaction qu'ils ne voient pas vraiment** (interface
compromise, `delegatecall` déguisé, `approve` illimité). Un multisig compte les signatures ; il ne
vérifie pas ce qu'elles autorisent.

### Comment VELLARA protège un Safe

| Barrière | Rôle |
|---|---|
| **Co-signature de politique** | VELLARA devient un owner du Safe et ne co-signe que les transactions conformes à la politique du client (contrats et fonctions autorisés, destinataires, plafonds sur 24 h). |
| **Guard on-chain** | Même avec toutes les signatures, le Safe refuse les `delegatecall`, les appels non listés, les `approve` non autorisés et les dépassements de plafond. |
| **Filet de sécurité post-quantique** | Des gardiens signant avec **LMS** (signatures à base de hachage, résistantes au quantique) peuvent geler le coffre et, après un délai de 7 jours, remplacer des clés compromises. |

**Le client garde toujours la main** : il peut quitter VELLARA seul, par une **sortie unilatérale**
programmée avec 7 jours de délai, que VELLARA ne peut pas bloquer. Seul un quorum de gardiens peut
l'annuler, et uniquement pour déclencher une reprise lorsque les clés client ont été volées.

### Principes

- **Non-custodial** : aucun fonds ni clé client chez VELLARA ; tout passe par le Safe du client.
- **Double barrière** : moteur de politiques hors chaîne *et* Guard on-chain, indépendants.
- **Rien d'irréversible en silence** : chaque gel, reprise ou sortie est public, horodaté et soumis à délai.
- **Signatures liées à leur contexte** : impossible de rejouer une approbation périmée.

### État du projet

- **Lot 1 — testnet** : contrats (Safe v1.5.0, Solidity), API de politiques et de co-signature,
  back-office, espace client, tests unitaires, fuzz, invariants, E2E et test système sur
  **Ethereum Sepolia**.
- **Lot 2 — à venir** : application mobile de confirmation hors bande, grappe multi-HSM,
  signatures ML-DSA, audit puis mainnet.

> ⚠️ Code non audité, **déployé uniquement sur réseaux de test**. Ne pas utiliser avec des fonds réels.

### Technologies

Solidity 0.8.28 · Foundry · Safe v1.5.0 · LMS (RFC 8554) · NestJS · PostgreSQL · Next.js · viem · SIWE · Playwright

---

<sub>Les dépôts de code sont privés pendant la phase de développement.</sub>
