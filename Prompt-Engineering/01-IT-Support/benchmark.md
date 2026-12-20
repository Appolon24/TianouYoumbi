# Benchmark — AI-Assisted IT Support

## 1. Identification

- **Auteur :** Charlot Appolon Tianou Youmbi
- **Projet :** TP n°1 — AI-Assisted IT Support
- **Domaine :** Prompt Engineering | Generative AI | IT Support
- **Incident :** INC-001 — ProfSvc sous Windows 11
- **Niveau de support :** L2
- **Début de l'expérimentation :** 18 décembre 2026
- **Baseline :** V1.0
- **Version optimisée :** V2.3
- **Type :** Expérimentation documentaire

## 2. Objectif

Mesurer l'amélioration de la qualité d'une réponse
générée par intelligence artificielle après
optimisation progressive d'un prompt professionnel
de support informatique.

L'objectif principal est de renforcer la sécurité,
la fiabilité du diagnostic et la préservation des
données utilisateur.

## 3. Méthodologie

1. Concevoir un prompt initial V1.0.
2. Définir un scénario de test INC-001.
3. Générer et archiver la réponse initiale.
4. Évaluer les forces et les faiblesses observées.
5. Optimiser progressivement le prompt.
6. Générer une nouvelle réponse avec la V2.3.
7. Évaluer et comparer les deux réponses.
8. Documenter les résultats et les limites.

## 4. Évolution des versions

| Version | Amélioration principale |
| --- | --- |
| [V1.0](prompts/prompt-v1.0.md) | Prompt initial structuré |
| [V2.0](prompts/prompt-v2.0.md) | Confidentialité, règles STOP et rollback |
| [V2.1](prompts/prompt-v2.1.md) | Réversibilité et diagnostic conditionnel |
| [V2.2](prompts/prompt-v2.2.md) | Validation renforcée des sauvegardes |
| [V2.3](prompts/prompt-v2.3.md) | Priorisation des règles et gestion des STOP simultanés |

## 5. Résultats quantitatifs

| Indicateur | V1.0 | V2.3 |
| --- | ---: | ---: |
| Note obtenue | 23/25 | 23,5/25 |
| Note maximale | 25 | 25 |
| Taux de réussite | 92 % | 94 % |

### Calcul de la progression

- Gain absolu : 23,5 - 23 = 0,5 point sur 25.
- Progression : 94 % - 92 % = 2 points de pourcentage.
- Amélioration relative : (23,5 - 23) / 23 × 100 = 2,17 %.

## 6. Comparaison qualitative des réponses

| Critère | V1.0 | V2.3 |
| --- | --- | --- |
| Diagnostic du profil temporaire | Identifié | Identifié |
| Cause racine | Non confirmée | Non confirmée |
| Hypothèses techniques | Classées par probabilité | Classées avec preuves et confiance |
| Préservation des données | Prioritaire | Prioritaire et encadrée |
| Règles d'arrêt | Précautions conditionnelles | STOP S1 à S7 structurés |
| STOP simultanés | Non formalisés | Pris en compte |
| BitLocker | Vérification demandée | Restrictions explicites |
| Validation des sauvegardes | Contrôles proposés | Critères renforcés |
| Réversibilité | Partiellement abordée | Classification R1/R2/R3 |
| Migration du profil | Plan alternatif | Conditionnée aux STOP |
| Journaux Windows | Collecte générale | Collecte ciblée sur 24 heures |
| Robocopy | Codes de retour explicités | Vérification explicite à compléter |
| Sources Microsoft | Références mentionnées | Références détaillées |

## 7. Cas significatif : gestion des règles STOP

La version V2.3 identifie simultanément deux
conditions bloquantes :

- S1 : absence de sauvegarde vérifiée.
- S3 : disponibilité de la clé BitLocker non confirmée.

La réponse suspend donc les réparations et la
migration, tout en maintenant les actions
autorisées sous conditions.

Cette observation illustre l'amélioration de
la sécurité décisionnelle du prompt optimisé.

## 8. Régressions et améliorations résiduelles

Malgré la progression globale, certains éléments
restent perfectibles :

- Contrôle explicite des codes de retour Robocopy.
- Précision des procédures de retour arrière.
- Classification de certaines opérations.
- Lisibilité de certains éléments.
- Exhaustivité de la prise en compte du contexte.
- Applicabilité des références techniques.

L'optimisation d'un prompt ne garantit pas
l'amélioration systématique de tous les critères.

## 9. Limites expérimentales

- Un seul scénario d'incident.
- Une seule réponse évaluée par version comparée.
- Modèle et paramètres exacts non documentés.
- Notation pédagogique et qualitative.
- Absence de tests de reproductibilité.
- Absence de tests d'injection de prompt.
- Aucune intervention sur un système réel.
- Aucune récupération effective de données démontrée.

Les résultats ne constituent pas une validation
statistique ni une qualification pour un usage
en production.

## 10. Documents expérimentaux

### Scénario

- [Incident INC-001](test-cases/INC-001.md)

### Réponses originales remises en forme

- [Réponse V1.0](results/response-v1.0.md)
- [Réponse V2.3](results/response-v2.3.md)

### Évaluations

- [Évaluation V1.0](evaluations/evaluation-v1.0.md)
- [Évaluation V2.3](evaluations/evaluation-v2.3.md)

## 11. Conclusion

L'optimisation progressive du prompt V1.0
vers la V2.3 a permis d'obtenir une amélioration
observée du score pédagogique de 92 % à 94 %.

Au-delà du gain numérique, l'amélioration
principale réside dans la formalisation des
règles de sécurité, la gestion des situations
bloquantes et l'encadrement des décisions
techniques.

Cette expérimentation montre l'intérêt d'une
démarche structurée de conception, de test,
d'évaluation et d'amélioration continue
des prompts professionnels.

**Amélioration relative observée : +2,17 %.**

**Statut : Expérimentation documentaire terminée.**
