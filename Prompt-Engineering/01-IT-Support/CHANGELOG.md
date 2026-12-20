# CHANGELOG — AI-Assisted IT Support

## Informations générales

- **Auteur :** Charlot Appolon Tianou Youmbi
- **Projet :** TP n°1 — AI-Assisted IT Support
- **Incident :** INC-001 — ProfSvc
- **Version initiale :** V1.0
- **Version finale :** V2.3
- **Début du projet :** 18 décembre 2026

Ce document retrace les principales évolutions
du prompt de support informatique, depuis sa
conception initiale jusqu'à sa version optimisée.

---

## [V2.3](prompts/prompt-v2.3.md) — Version finale

### Ajouts et améliorations

- Hiérarchisation explicite des règles.
- Gestion simultanée de plusieurs STOP.
- Priorité des STOP sur les décisions de réparation.
- Renforcement du traitement de BitLocker.
- Prise en compte d'une clé de récupération non confirmée.
- Encadrement de la migration après un échec.
- Harmonisation des critères de décision et d'escalade.
- Rétablissement exact du rôle Support IT L2 initial.

### Résultat de l'évaluation

- Note de conception du prompt : 3/3.
- Note de la réponse générée : 23,5/25.
- Taux de réussite de la réponse : 94 %.

### Statut

Version finale retenue pour cette expérimentation.

---

## [V2.2](prompts/prompt-v2.2.md)

### Ajouts et améliorations

- Retour à un périmètre de support de niveau 2.
- Validation renforcée des sauvegardes.
- Ouverture effective des fichiers sauvegardés.
- Prise en compte du chiffrement EFS.
- Exigence d'un support de sauvegarde indépendant.
- Distinction entre sauvegarde de fichiers et système.
- Renforcement du STOP relatif aux défaillances matérielles.
- Suppression de toute garantie absolue de récupération.

### Résultat de l'évaluation

- Note de conception du prompt : 2,95/3.

---

## [V2.1](prompts/prompt-v2.1.md)

### Ajouts et améliorations

- Classification de la réversibilité R1, R2 et R3.
- Distinction entre retour arrière exact, partiel
  et absence de retour arrière exact.
- Utilisation conditionnelle de SFC et DISM.
- Protection de la ruche originale NTUSER.DAT.
- Collecte ciblée des journaux.
- Amélioration des conditions STOP.
- Renforcement de la confidentialité.

### Résultat de l'évaluation

- Note de conception du prompt : 2,85/3.

---

## [V2.0](prompts/prompt-v2.0.md)

### Ajouts et améliorations

- Séparation des données et des instructions.
- Introduction des règles de confidentialité.
- Introduction des sept règles d'arrêt STOP.
- Formalisation du retour arrière.
- Arbre décisionnel obligatoire.
- Classification des hypothèses par niveau de confiance.
- Exigence de références techniques Microsoft.
- Critères de réussite mesurables.

### Résultat de l'évaluation

- Note de conception du prompt : 2,75/3.

### Limite identifiée

Le rôle initial de niveau 2 avait été remplacé
par un rôle de niveau 3. Ce changement a été
corrigé dans les versions suivantes.

---

## [V1.0](prompts/prompt-v1.0.md) — Baseline

### Création initiale

- Définition du rôle Support IT L2.
- Description du contexte technique.
- Définition des objectifs.
- Structuration des instructions.
- Définition du format de réponse.
- Prise en compte des contraintes de sécurité.

### Résultat de l'évaluation

- Composantes du Prompt Engineering : 6/6.
- Note de conception initiale : 2/2.
- Note de la réponse générée : 23/25.
- Taux de réussite de la réponse : 92 %.

### Statut

Version initiale conservée comme référence.

---

## Bilan de l'évolution

| Version | Note de conception | Note de la réponse |
| --- | ---: | ---: |
| V1.0 | 2/2 | 23/25 |
| V2.0 | 2,75/3 | Non évaluée |
| V2.1 | 2,85/3 | Non évaluée |
| V2.2 | 2,95/3 | Non évaluée |
| V2.3 | 3/3 | 23,5/25 |

Les notes de conception et les notes des
réponses constituent deux évaluations distinctes.

Les versions intermédiaires ont été évaluées
sur leur conception, sans benchmark documenté
de leurs réponses respectives.

### Résultat final

- Cinq versions du prompt archivées.
- Deux réponses comparées.
- Progression de 92 % à 94 %.
- Gain relatif observé : +2,17 %.

## Référence

Consulter le [benchmark comparatif](benchmark.md)
pour les résultats détaillés et les limites
de l'expérimentation.
