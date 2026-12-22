# Rapport d'analyse SOC N2 — INC-002

**Projet :** TP n°2 — Cybersecurity Incident Analysis V1.0

**Environnement :** PME de 120 postes — Microsoft 365

**Analyste :** SOC niveau 2

**Statut :** Investigation en cours

Simulation professionnelle — données fictives

## 1. Synthèse exécutive

- **Qualification :** tentative de phishing par usurpation apparente de Microsoft 365.
- **Gravité :** élevée, compte tenu du clic déclaré et du risque de compromission.
- **Niveau de confiance :** élevé concernant le phishing ; compromission effective non confirmée.

## 2. Analyse du courriel

### Faits observés et anomalies

| Élément | Résultat | Interprétation |
| --- | --- | --- |
| Received | Relais SMTP externe | Origine réelle de l'attaquant non établie |
| SPF | Softfail | Autorisation de l'expéditeur non validée |
| DKIM | None | Absence de signature |
| DMARC | Fail | Échec de l'authentification avec alignement |
| From / Reply-To | Domaines différents | Discordance suspecte |
| Objet | Suspension sous 24 h | Pression psychologique |
| URL | Domaine différent de l'expéditeur | Redirection suspecte |
| Pièce jointe | Fichier HTML | Contenu inconnu |
| Instruction adressée à l'IA | Injection de prompt | Instruction ignorée |

Les échecs d'authentification renforcent la suspicion sans démontrer, à eux seuls, la malveillance du courriel.

Microsoft Learn

### Chronologie de l'incident

14 avril 2025

1. **08:58:12 — Date d'envoi déclarée** — En-tête Date
2. **08:58:41 — Passage par le relais SMTP** — En-tête Received
3. **09:05 — Clic sur le lien** — Déclaration utilisateur
4. **09:12 — Signalement de l'incident** — Fait rapporté

**Correction par rapport au rapport précédent :** 09:12 correspond au signalement, et non à la réception du courriel. Aucune incohérence chronologique apparente n'est donc constatée, sous réserve d'horloges synchronisées.

**Hypothèse :** tentative de vol d'identifiants Microsoft 365.

**Inconnus :** contenu de la pièce jointe, destination effective du navigateur, activité réseau et état du MFA.

## 3. Tableau des IOC et observables

| Type | Valeur défangée | Source | Confiance dans l'observation |
| --- | --- | --- | --- |
| IP | `198[.]51[.]100[.]23` | Received | Élevée |
| Domaine | `mail-relay[.]example[.]net` | Received | Élevée |
| Domaine | `microsoft-support[.]example[.]org` | From | Élevée |
| Domaine | `secure-m365-notice[.]example[.]net` | Reply-To / SMTP | Élevée |
| Domaine | `login-m365-verif[.]example[.]net` | Corps | Élevée |
| E-mail | `no-reply@microsoft-support[.]example[.]org` | From | Élevée |
| E-mail | `support@secure-m365-notice[.]example[.]net` | Authentication-Results | Élevée |
| E-mail | `helpdesk-verif@secure-m365-notice[.]example[.]net` | Reply-To | Élevée |
| URL | `hxxps://login-m365-verif[.]example[.]net/auth?u=c.leroy` | Corps | Élevée |
| Fichier | `Facture_0414.html` | Corps | Élevée |
| SHA-256 | Non disponible | Pièce jointe | Non évaluée |

La confiance concerne l'observation des indicateurs, pas leur malveillance effective. L'adresse IP appartient notamment à une plage réservée à la documentation.

rfc-editor.org

## 4. Qualification de l'incident

| Niveau d'exposition | État |
| --- | --- |
| Courriel reçu | Rapporté |
| Lien cliqué | Déclaré |
| Identifiants saisis | Non déclaré |
| Pièce jointe ouverte | Non déclaré |
| Compromission effective | Non confirmée |

**Gravité élevée :** le clic déclaré constitue une exposition potentielle, aggravée par l'absence de couverture EDR complète et de journaux réseau disponibles.

## 5. Risques classés

| Risque | Gravité potentielle | État |
| --- | --- | --- |
| Vol d'identifiants | Élevée | Non confirmé |
| Détournement de session | Élevée | Inconnu |
| Infection du poste | Élevée | Non démontrée |
| Divulgation de données | Élevée | Non démontrée |
| Propagation interne | Élevée | À investiguer |

## 6. Remédiation ordonnée

1. **Préservation des preuves**

   Conserver le courriel original, les en-têtes, la pièce jointe et les journaux disponibles. Informer le RSSI.

2. **Confinement**

   Mettre le courriel en quarantaine. Rechercher les autres destinataires et empêcher tout nouveau clic.

3. **Investigation**

   Examiner les connexions Entra ID, les journaux d'audit et les traces du navigateur. Analyser la pièce jointe exclusivement dans un environnement isolé autorisé.

4. **Éradication conditionnelle**

   Réinitialiser le mot de passe, révoquer les sessions ou isoler le poste selon les indices de compromission recueillis.

5. **Prévention**

   Renforcer le MFA, la protection antiphishing, la couverture EDR et la sensibilisation du personnel.

Cette démarche suit les principes d'investigation et de remédiation recommandés par Microsoft.

Microsoft Learn

Si une violation de données personnelles est identifiée, associer le DPO pour examiner les obligations de notification.

## 7. Questions ouvertes

1. Le MFA est-il activé sur le compte concerné ?
2. Les journaux Entra ID révèlent-ils des connexions inhabituelles ?
3. Les traces locales du navigateur indiquent-elles une redirection, une connexion ou un téléchargement ?

**Verdict final SOC N2 :** phishing fortement probable, exposition potentielle et compromission non confirmée.

Aucune action réelle n'a été exécutée. Masquer les données sensibles avant tout partage avec une IA.

INC-002 — Incident maintenu ouvert
