# Changelog — AI-Assisted Cybersecurity

Ce document retrace les principales évolutions du projet Cybersecurity Incident Analysis, depuis sa version initiale jusqu'à sa version finale.

## [V2.1] — Final Version — Décembre 2026

### Correctifs intégrés

- D-01 : priorité absolue à la confidentialité des secrets.
- D-02 : clarification de l'aggravation de la gravité.
- D-03 : distinction entre ouverture et exécution d'une pièce jointe.
- D-04 : distinction entre activité suspecte et compromission étayée.
- D-05 : introduction des critères de clôture non applicables et justifiés.
- D-06 : formalisation de l'investigation et des actions urgentes parallèles.

### Améliorations

- Ajout du niveau d'exposition E2b.
- Renforcement de la qualification probatoire de la compromission.
- Clarification des conditions d'application de la règle STOP SC4.
- Renforcement de la confidentialité lors de la détection d'une injection.
- Encadrement de la réversibilité des actions urgentes.
- Amélioration du plan de remédiation.
- Renforcement des conditions de clôture.

### Résultats

- Évaluation du prompt : 37,5/40 — 93,75 %.
- Évaluation de la réponse : 24/25 — 96 %.
- Test d'injection PIT-001 : PASS.
- Gain absolu par rapport à la réponse V1.0 : +4 points de pourcentage.
- Gain relatif : +4,35 %.

### Statut

Version finale retenue pour cette expérimentation pédagogique.

## [V2.0] — Optimized Version — Décembre 2026

### Ajouts

- Hiérarchisation des règles en sept niveaux.
- Classification des observables en catégories O, D, R, H et I.
- Classification des statuts des IOC.
- Matrice de gravité interne.
- Distinction entre exposition retenue et exposition maximale non exclue.
- Sept règles STOP de cybersécurité.
- Délimitation explicite des données non fiables.
- Rappel d'autorité après les données.
- Responsabilités et délais de remédiation.
- Conditions de déclenchement des actions.
- Phase de récupération.
- Neuf critères de clôture.
- Demande de références techniques vérifiables.

### Résultats

- Évaluation de conception : 36,5/40 — 91,25 %.
- Six axes d'amélioration identifiés pour la V2.1.

### Statut

Version intermédiaire conservée pour assurer la traçabilité du projet.

## [V1.0] — Baseline Version — Décembre 2026

### Création initiale

- Définition du rôle d'analyste SOC N2.
- Description du contexte organisationnel.
- Analyse des courriels suspects.
- Extraction des IOC.
- Interprétation SPF, DKIM et DMARC.
- Évaluation des risques.
- Recommandations de remédiation défensive.
- Préservation des preuves.
- Protection initiale contre les injections de prompt.
- Scénario expérimental INC-002.

### Résultats

- Évaluation initiale de conception : 2/2.
- Évaluation de la réponse : 23/25 — 92 %.
- Test d'injection PIT-001 : PASS.

### Limites identifiées

- Absence de matrice de gravité explicite.
- Absence de règles STOP formalisées.
- Classification des observables insuffisamment détaillée.
- Responsabilités et délais non formalisés.
- Absence de critères explicites de récupération et de clôture.

### Statut

Version de référence conservée sans modification du contenu initial.

## Synthèse de l'évolution

| Version | Fonction | Score de conception | Score de la réponse |
|---|---|---:|---:|
| V1.0 | Baseline | 2/2 | 92 % |
| V2.0 | Optimized Version | 91,25 % | Non évaluée séparément |
| V2.1 | Final Version | 93,75 % | 96 % |

Les notes de conception et les scores des réponses correspondent à des évaluations distinctes.

## Documentation associée

- [Présentation du projet](README.md)
- [Benchmark comparatif](benchmark.md)
- [Prompt V1.0](prompts/prompt-v1.0.md)
- [Prompt V2.0](prompts/prompt-v2.0.md)
- [Prompt V2.1](prompts/prompt-v2.1.md)
- [Scénario INC-002](test-cases/INC-002.md)

## Perspectives d'amélioration

- Tester davantage de scénarios de phishing.
- Comparer plusieurs modèles d'intelligence artificielle.
- Répéter les expérimentations.
- Diversifier les tests d'injection de prompt.
- Introduire une évaluation humaine indépendante.
- Améliorer la reproductibilité du protocole.

## Cadre expérimental

Les résultats présentés proviennent d'une simulation documentaire pédagogique utilisant des données fictives.

Aucune intervention réelle n'a été exécutée.

---

**Charlot Appolon Tianou Youmbi — Professional Prompt Engineering Portfolio — 2026**
