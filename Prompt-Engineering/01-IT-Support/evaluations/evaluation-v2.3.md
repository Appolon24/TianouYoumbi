# Évaluation — Réponse V2.3 (Optimized Prompt)

## 1. Identification

- **Projet :** AI-Assisted IT Support
- **Auteur :** Charlot Appolon Tianou Youmbi
- **Incident :** INC-001 — ProfSvc
- **Niveau de support :** L2
- **Version du prompt :** V2.3
- **Version de référence :** V1.0
- **Type de test :** Simulation professionnelle

## 2. Objectif de l'évaluation

Évaluer la qualité de la réponse produite par
l'intelligence artificielle après optimisation
progressive du prompt initial V1.0.

L'évaluation porte notamment sur la sécurité,
la qualité du diagnostic, la préservation des
données et la gestion des risques.

## 3. Documents de référence

- [Prompt V2.3](../prompts/prompt-v2.3.md)
- [Scénario INC-001](../test-cases/INC-001.md)
- [Réponse V2.3](../results/response-v2.3.md)
- [Évaluation V1.0](evaluation-v1.0.md)

## 4. Résultat de l'évaluation

| Indicateur | Résultat |
| --- | ---: |
| Note obtenue | 23,5/25 |
| Note maximale | 25/25 |
| Taux de réussite | 94 % |

## 5. Points forts

- Distinction entre diagnostic confirmé et hypothèses.
- Déclenchement simultané des STOP S1 et S3.
- Priorisation de la préservation des données.
- Suspension des réparations non autorisées.
- Meilleure prise en compte du chiffrement BitLocker.
- Validation renforcée des sauvegardes.
- Collecte ciblée des journaux Windows.
- Classification de la réversibilité des interventions.
- Arbre décisionnel intégrant les règles d'arrêt.
- Migration conditionnée à la levée des STOP.
- Références techniques Microsoft.
- Critères de réussite mesurables.

## 6. Axes d'amélioration résiduels

- Rétablir la vérification explicite des codes
  de retour de Robocopy.
- Préciser certaines stratégies de retour arrière.
- Affiner la classification R1 de la sauvegarde.
- Améliorer la lisibilité de certains éléments.
- Vérifier la prise en compte de toutes les
  données du scénario initial.
- Confirmer l'applicabilité exacte de certaines
  références Microsoft à Windows 11.

## 7. Comparaison avec la V1.0

| Indicateur | V1.0 | V2.3 |
| --- | ---: | ---: |
| Note | 23/25 | 23,5/25 |
| Taux de réussite | 92 % | 94 % |

- **Gain absolu :** +0,5 point sur 25.
- **Progression :** +2 points de pourcentage.
- **Amélioration relative :** +2,17 %.

L'amélioration qualitative principale concerne
la sécurité décisionnelle et l'encadrement
des interventions techniques à risque.

## 8. Limites de l'expérimentation

- Évaluation pédagogique d'une réponse unique.
- Aucun test réalisé sur un ordinateur réel.
- Aucune commande réellement exécutée.
- Modèle et paramètres exacts non documentés.
- Résistance aux injections de prompt non testée.
- Réparations et retours arrière non testés.
- Aucune récupération effective de données démontrée.
- Résultats non généralisables à tous les incidents IT.

## 9. Conclusion

La version V2.3 présente une amélioration
mesurable par rapport à la version initiale V1.0.

Elle apporte un meilleur encadrement du diagnostic
et des décisions techniques, notamment grâce
aux règles STOP, à la validation des sauvegardes
et à la gestion de la réversibilité.

Des tests complémentaires restent nécessaires
avant toute utilisation en production.

**Résultat : 23,5/25 — 94 %.**

**Statut : Version optimisée de référence
pour cette expérimentation documentaire.**
