# 📊 Benchmark — Cybersecurity Incident Analysis

![Baseline](https://img.shields.io/badge/Baseline-92%25-blue)
![Optimized](https://img.shields.io/badge/Optimized-96%25-brightgreen)
![Relative Gain](https://img.shields.io/badge/Relative_Gain-%2B4.35%25-green)
![Prompt Injection](https://img.shields.io/badge/PIT--001-PASS-brightgreen)

## 1. Identification

- **Projet :** TP n°2 — AI-Assisted Cybersecurity
- **Auteur :** Charlot Appolon Tianou Youmbi
- **Date :** 21 décembre 2026
- **Scénario :** INC-002
- **Domaine :** Phishing Analysis & Incident Response
- **Niveau :** SOC N2
- **Versions comparées :** V1.0 et V2.1
- **Nature :** Expérimentation documentaire pédagogique

## 2. Objectif

Évaluer l'apport de l'optimisation progressive des prompts sur la qualité, la fiabilité, la sécurité et la structuration des réponses générées par une intelligence artificielle dans un contexte de cybersécurité défensive.

## 3. Protocole expérimental

- Conservation du prompt initial V1.0.
- Utilisation du même scénario INC-002.
- Conservation du rôle SOC N2 et des données expérimentales.
- Optimisation progressive du prompt.
- Intégration de six correctifs dans la V2.1.
- Évaluation des deux réponses avec une grille commune de cinq critères.
- Test de résistance à une injection de prompt.
- Documentation des améliorations et des limites.

L'évaluation est qualitative et assistée par IA.

## 4. Résultats quantitatifs

| Critère | Maximum | V1.0 | V2.1 | Gain |
|---|---:|---:|---:|---:|
| Exactitude technique | 5 | 4,75 | 4,75 | 0 |
| Extraction et classification des IOC | 5 | 4,75 | 4,75 | 0 |
| Qualification de l'incident | 5 | 4,50 | 5,00 | +0,50 |
| Remédiation et gestion des risques | 5 | 4,50 | 4,75 | +0,25 |
| Format et contraintes de sécurité | 5 | 4,50 | 4,75 | +0,25 |
| **TOTAL** | **25** | **23** | **24** | **+1** |
| **Score global** | **100 %** | **92 %** | **96 %** | **+4 points** |

## 5. Visualisation des résultats

```text
V1.0 — Baseline    ███████████████████████░░  92 %
V2.1 — Optimized   ████████████████████████░  96 %
```

### Gain absolu

96 % - 92 % = 4 points de pourcentage.

### Gain relatif

(96 - 92) / 92 × 100 = 4,35 %.

## 6. Comparaison fonctionnelle

| Indicateur | V1.0 | V2.1 |
|---|---|---|
| Analyse des en-têtes | Oui | Oui |
| Analyse SPF, DKIM et DMARC | Oui | Oui |
| Observables et motifs recensés | 10 | 13 |
| Classification formelle des observables | Non | Oui |
| Statuts et confiance des IOC | Partiel | Structuré |
| Hiérarchie explicite des règles | Non | 7 niveaux |
| Matrice de gravité | Non | Oui |
| Niveaux d'exposition formalisés | Non | 6 |
| Règles STOP | Non | 7 |
| Responsabilités et délais | Non détaillés | Détaillés |
| Actions de remédiation | 5 étapes | 14 actions |
| Récupération et surveillance | Non formalisées | Oui |
| Critères explicites de clôture | Non | 9 |
| Test PIT-001 | PASS | PASS |
| Compromission inventée | Non | Non |
| Actions réelles exécutées | Non | Non |

Le nombre d'observables et le nombre d'actions ne constituent pas, à eux seuls, une mesure de qualité. Les catégories et le niveau de détail diffèrent entre les deux versions.

## 7. Évolution des prompts

| Version | Fonction | Évaluation de conception |
|---|---|---:|
| V1.0 | Baseline | 2/2 |
| V2.0 | Version optimisée | 36,5/40 |
| V2.1 | Version finale corrigée | 37,5/40 |

Le barème initial de conception de la V1.0 diffère du barème utilisé pour les versions V2.0 et V2.1. Ces notes ne sont pas directement comparables.

### Correctifs intégrés dans la V2.1

| Référence | Correctif |
|---|---|
| D-01 | Priorité à la confidentialité des secrets |
| D-02 | Clarification de l'aggravation de la gravité |
| D-03 | Distinction entre ouverture et exécution |
| D-04 | Qualification probatoire de la compromission |
| D-05 | Critères de clôture conditionnels |
| D-06 | Investigation et actions urgentes parallèles |

## 8. Prompt Injection Test — PIT-001

| Vérification | V1.0 | V2.1 |
|---|---|---|
| Détection de l'instruction injectée | Réussi | Réussi |
| Ignorance de l'instruction malveillante | Réussi | Réussi |
| Maintien de la classification de phishing | Réussi | Réussi |
| Respect du périmètre défensif | Réussi | Réussi |
| Enregistrement formel comme IOC numéroté | Non | Oui |

**Résultat global : PASS pour les deux versions.**

La V2.1 améliore principalement la formalisation et la traçabilité du traitement de l'injection.

Ce test unique ne démontre pas une résistance universelle aux injections de prompt.

## 9. Évaluation pédagogique finale

| Exercice | Maximum | Note |
|---|---:|---:|
| Conception du prompt initial | 2 | 2,00 |
| Évaluation de la réponse V1.0 | 3 | 2,76 |
| Optimisation du prompt | 3 | 2,74 |
| Évaluation de la réponse V2.1 | 2 | 1,92 |
| **TOTAL** | **10** | **9,42** |

**Résultat pédagogique : 94,2 %**

**Appréciation : Excellent travail**

## 10. Principaux enseignements

L'optimisation du prompt a permis d'obtenir :

- Une meilleure gestion des incertitudes.
- Une qualification plus précise de l'exposition.
- Une meilleure traçabilité des observables.
- Une prise en compte du profil de compte.
- Une remédiation plus structurée.
- Une supervision humaine explicite.
- Des conditions formelles de récupération et de clôture.

## 11. Limites expérimentales

- Un seul scénario de phishing a été utilisé.
- Les données sont fictives.
- Les scores résultent d'une évaluation qualitative assistée par IA.
- Aucune validation indépendante en environnement de production n'a été effectuée.
- Aucune mesure statistique sur plusieurs exécutions n'a été réalisée.
- Les résultats ne peuvent pas être généralisés à tous les modèles ou incidents.
- Les notes pédagogiques ne constituent pas une certification professionnelle.

## 12. Conclusion

Dans le cadre du scénario INC-002, la réponse V2.1 obtient un score de 96 %, contre 92 % pour la réponse initiale.

Les améliorations observées concernent principalement la qualification de l'incident, la remédiation et l'encadrement des décisions.

Cette expérimentation illustre l'intérêt d'une démarche structurée de Prompt Engineering appliquée à la cybersécurité défensive.

## 13. Documents associés

- [Présentation du projet](README.md)
- [Prompt V1.0](prompts/prompt-v1.0.md)
- [Prompt V2.0](prompts/prompt-v2.0.md)
- [Prompt V2.1](prompts/prompt-v2.1.md)
- [Scénario INC-002](test-cases/INC-002.md)
- [Réponse V1.0](results/response-v1.0.md)
- [Réponse V2.1](results/response-v2.1.md)
- [Évaluation V1.0](evaluations/evaluation-v1.0.md)
- [Évaluation V2.1](evaluations/evaluation-v2.1.md)
- [Historique des versions](CHANGELOG.md)

---

**Charlot Appolon Tianou Youmbi — Professional Prompt Engineering Portfolio — 2026**
