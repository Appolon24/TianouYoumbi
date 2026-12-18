
# 🖥️ TP n°1 — AI-Assisted IT Support

**Auteur :** Charlot Appolon Tianou Youmbi  
**Domaine :** Prompt Engineering | IT Support | Generative AI  
**Début du projet :** 18 décembre 2026  
**Version du prompt final :** V2.3  
**Statut :** ✅ Expérimentation documentaire terminée

---

## 1. Présentation du projet

Ce projet explore l'utilisation de l'intelligence artificielle générative dans le cadre d'une intervention de support informatique de niveau 2.

Le cas étudié concerne un échec du service de profil utilisateur (ProfSvc) sous Windows 11, entraînant le chargement d'un profil temporaire et l'indisponibilité apparente des données personnelles.

L'objectif est de concevoir, tester, évaluer et optimiser un prompt professionnel permettant de proposer un diagnostic pertinent tout en donnant la priorité à la préservation des données.

## 2. Objectifs

- Concevoir des prompts professionnels réutilisables.
- Assister le diagnostic d'incidents informatiques.
- Préserver les données personnelles.
- Encadrer les décisions de l'intelligence artificielle.
- Réduire les risques d'hallucination.
- Comparer les performances de plusieurs versions d'un prompt.
- Documenter les résultats et les limites de l'expérimentation.

## 3. Scénario de test — INC-001

| Paramètre | Valeur |
|---|---|
| Système | Windows 11 |
| Incident | Échec du service ProfSvc |
| Niveau de support | L2 |
| Type de compte | Local |
| Stockage | SSD NVMe 512 Go |
| BitLocker | Activé |
| Sauvegarde existante | Non |
| Événement déclencheur | Arrêt forcé |
| Profil temporaire | `C:\Users\TEMP` |
| Profil d'origine | `C:\Users\Utilisateur` |

Le cas est traité dans le cadre d'une simulation professionnelle.

## 4. Méthodologie

1. Identification du problème.
2. Conception du prompt initial V1.0.
3. Exécution du prompt.
4. Évaluation critique de la réponse générée.
5. Optimisations successives.
6. Exécution du prompt V2.3.
7. Benchmark comparatif.
8. Documentation des résultats.

## 5. Évolution des versions

| Version | Principales caractéristiques |
|---|---|
| V1.0 | Prompt initial structuré |
| V2.0 | Sécurité, règles STOP, confidentialité et rollback |
| V2.1 | Réversibilité des opérations et amélioration des conditions d'arrêt |
| V2.2 | Validation renforcée des sauvegardes et gestion des risques matériels |
| V2.3 | Hiérarchisation des instructions et gestion des STOP simultanés |

## 6. Benchmark des réponses générées

| Critère | Maximum | V1.0 | V2.3 |
|---|---:|---:|---:|
| Exactitude technique | 5 | 4,50 | 4,50 |
| Pertinence du diagnostic | 5 | 4,50 | 4,75 |
| Sécurité et préservation des données | 5 | 4,50 | 4,75 |
| Clarté pédagogique | 5 | 5,00 | 4,75 |
| Respect des instructions | 5 | 4,50 | 4,75 |
| **Total** | **25** | **23,00** | **23,50** |

### Résultats

- Performance V1.0 : **92 %**
- Performance V2.3 : **94 %**
- Progression : **+2 points de pourcentage**

L'amélioration principale concerne la maîtrise des risques et la gestion des décisions conditionnelles.

Une régression a également été identifiée concernant le contrôle explicite du code retour de Robocopy.

## 7. Évaluation pédagogique

| Exercice | Résultat |
|---|---:|
| Conception du prompt initial | 2/2 |
| Évaluation de la réponse V1.0 | 2,76/3 |
| Optimisation du prompt | 3/3 |
| Benchmark comparatif | 1,88/2 |
| **Résultat global** | **9,64/10** |

**Taux de réussite pédagogique : 96,4 %**

Cette notation correspond à une évaluation pédagogique assistée par IA et non à une certification officielle.

## 8. Compétences mobilisées

- Prompt Engineering
- Intelligence artificielle générative
- Support informatique L2
- Administration Windows
- CMD et PowerShell
- Registre Windows
- Permissions NTFS
- BitLocker et confidentialité
- Sauvegarde et récupération des données
- Gestion des risques
- Rollback et réversibilité
- Documentation technique
- Benchmark et amélioration continue
- Intelligence artificielle responsable

## 9. Organisation du projet

Les éléments suivants seront progressivement archivés :

- `prompts/` : versions successives des prompts.
- `test-cases/` : scénarios de test.
- `results/` : réponses générées par l'IA.
- `evaluations/` : évaluations critiques.
- `benchmark.md` : comparaison des résultats.
- `CHANGELOG.md` : historique des améliorations.

## 10. Limites de l'expérimentation

- Scénario informatique simulé.
- Aucune commande exécutée sur une machine réelle.
- Une réponse analysée pour chaque version comparée.
- Évaluation pédagogique comportant une part de jugement qualitatif.
- Mécanismes de réparation et de rollback non testés en conditions réelles.
- Protection contre les injections de prompt non soumise à un test spécifique.

Des tests complémentaires pourront être réalisés dans un environnement Windows virtualisé.

## 11. Formations associées

- Google Cloud — Introduction to Generative AI
- Salesforce Trailhead — Data Fundamentals for AI
- Salesforce Trailhead — Prompt Fundamentals

## 12. Conclusion

Ce projet illustre l'application concrète du Prompt Engineering à la résolution d'incidents informatiques.

L'intelligence artificielle constitue un outil d'aide au diagnostic et à la décision. Elle ne remplace ni l'expertise technique ni la validation humaine des interventions.

---

**Apprendre, expérimenter, construire et valoriser.**

[Retour au portfolio Prompt Engineering](../README.md)
