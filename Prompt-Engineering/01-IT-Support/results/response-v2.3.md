# TP n°1 — AI-Assisted IT Support

> Note d’archivage : réponse V2.3 réunie à partir des sections 1 à 3 transmises dans la conversation et des sections 4 à la conclusion transmises en Markdown. Mise en forme harmonisée, contenu technique non corrigé. Les références sont conservées telles que fournies.

## Rapport d'intervention technique — Niveau 2

**Incident : échec du service de profil utilisateur (ProfSvc) sous Windows 11**

## 1. Résumé et statut de l'incident

**STOP — S1** — Aucune sauvegarde vérifiée

**STOP — S3** — Disponibilité de la clé BitLocker non confirmée

- Windows a chargé un profil temporaire `C:\Users\TEMP` après un arrêt forcé.
- Le dossier du profil d'origine est toujours présent, ce qui laisse envisager une récupération des données.
- Toute réparation du registre, migration du profil ou opération nécessitant un redémarrage est actuellement suspendue.

**Diagnostic préliminaire :** défaillance probable du chargement du profil utilisateur d'origine, et non réinitialisation complète de Windows.

**Priorité absolue :** préserver les données personnelles avant de réparer le système.

## 2. Données de l'incident

### 2.1. Informations déjà collectées

| Paramètre | Valeur constatée |
| --- | --- |
| Système d'exploitation | Windows 11 |
| Type de compte | Local |
| Poste | Ordinateur portable |
| Stockage | SSD NVMe de 512 Go |
| BitLocker | Activé |
| OneDrive | Non synchronisé |
| Sauvegarde récente | Non disponible |
| Autre compte administrateur | Disponible |
| Événement déclencheur | Arrêt forcé |
| Profil actuellement chargé | `C:\Users\TEMP` |
| Profil habituel | `C:\Users\Utilisateur` |
| Dossier d'origine | Toujours présent |
| Journaux d'événements | Non collectés |
| Registre ProfileList | Non vérifié |

### 2.2. Informations manquantes

- Disponibilité de la clé de récupération BitLocker.
- État matériel et logique du SSD.
- Édition et version exacte de Windows 11.
- Présence éventuelle d'une clé `.bak` dans ProfileList.
- État du fichier `NTUSER.DAT`.
- Permissions NTFS et lisibilité effective des fichiers personnels.
- Objectif précis de restauration.

### 2.3. Trois questions prioritaires

1. Disposez-vous de la clé de récupération BitLocker ? Répondez uniquement par oui, non ou indéterminé, sans communiquer la clé.
2. Avez-vous constaté des lenteurs extrêmes, des blocages inhabituels, des erreurs de lecture ou une disparition intermittente du SSD ?
3. Souhaitez-vous récupérer uniquement vos données personnelles ou restaurer intégralement votre environnement Windows, applications et paramètres compris ?

La procédure suivante constitue un **plan provisoire d'intervention**, établi sans attendre les réponses à ces trois questions.

### 2.4. Bilan des règles d'arrêt

| Règle | Statut | Justification |
| --- | --- | --- |
| S1 — Sauvegarde | Actif | Aucune sauvegarde vérifiée |
| S2 — Défaillance matérielle | À vérifier | État du SSD inconnu |
| S3 — BitLocker | Actif | Clé non confirmée |
| S4 — Profil de domaine | Non actif | Compte local |
| S5 — Action irréversible non justifiée | Non déclenché | Aucune action R3 autorisée |
| S6 — Échec de réparation | Non déclenché | Aucune réparation réalisée |
| S7 — Action destructive | Non déclenché | Aucune action destructive demandée |

## 3. Hypothèses techniques classées par probabilité

### Mécanisme probable de l'incident

**Arrêt forcé**

**Échec du chargement du profil d'origine**

Cause exacte à déterminer

ProfileList

NTUSER.DAT

**Chargement d'un profil temporaire**  
`C:\Users\TEMP`

Bureau réinitialisé et fichiers personnels non visibles

### Hypothèse 1 — Anomalie d'association du profil dans ProfileList

Probable

**Éléments favorables :**

- Chargement d'un profil temporaire.
- Présence du dossier d'origine.
- Incident consécutif à un arrêt forcé.

**Éléments limitants :** aucune clé `.bak` ni valeur `ProfileImagePath` n'a encore été examinée.

**Test de confirmation :** inspection en lecture seule de ProfileList et comparaison du SID du compte concerné avec le chemin du profil enregistré.

### Hypothèse 2 — Corruption ou indisponibilité de NTUSER.DAT

Probable

Le fichier `NTUSER.DAT` contient une partie essentielle des paramètres du registre propres à l'utilisateur.

**Éléments favorables :**

- Arrêt brutal du système.
- Échec de chargement du profil.
- Paramètres personnels devenus indisponibles.

**Éléments limitants :** aucune erreur spécifique à cette ruche n'a été relevée.

**Test de confirmation :** vérifier sa présence, consulter les journaux ProfSvc et tester ultérieurement le chargement d'une copie de travail de la ruche.

### Hypothèse 3 — Permissions NTFS incorrectes ou fichier verrouillé

Supposé

**Éléments favorables :** le dossier existe, mais Windows ne parvient pas à exploiter normalement le profil.

**Éléments limitants :** aucune erreur d'accès refusé ni modification récente des permissions n'a été signalée.

**Test de confirmation :** consultation des permissions NTFS et recherche d'erreurs d'accès ou de partage dans les journaux.

### Hypothèse 4 — Défaillance du SSD ou du système de fichiers NTFS

Supposé

**Éléments favorables :** arrêt forcé susceptible d'avoir interrompu des écritures.

**Éléments limitants :** aucune erreur de lecture ni dégradation matérielle n'est actuellement documentée.

**Test de confirmation :** consultation des indicateurs de santé du SSD et des journaux système.

### Hypothèse 5 — Corruption des fichiers système de Windows

Supposé

**Éléments favorables :** arrêt inattendu de Windows.

**Éléments limitants :** Windows reste fonctionnel et aucun indice de corruption générale du système n'a été fourni.

**Test de confirmation :** rechercher des défaillances système indépendantes du profil utilisateur.

**Conclusion :** le chargement du profil temporaire est constaté. En revanche, la cause racine n'est pas encore confirmée. L'arrêt forcé constitue un déclencheur plausible, pas une preuve de corruption.

## 4. Arbre décisionnel

**Incident ProfSvc**

**STOP S1 à S7 présents ?**

Oui : S1 et S3 actuellement actifs.

Oui

Diagnostic et sauvegarde uniquement, selon les restrictions applicables.

Non

Poursuivre les contrôles avant réparation.

**Signes matériels ou erreurs disque ?**

Oui : S2 : escalade ou copie prioritaire selon gravité.

Non : Poursuivre le diagnostic.

**Données personnelles présentes et lisibles ?**

Oui : Sauvegarder et vérifier.

Non : Escalader pour récupération.

**Clé ProfileList .bak présente ?**

Oui : Vérifier le SID et le chemin associé.

Non : Examiner les autres causes.

**NTUSER.DAT chargeable sur une copie ?**

Oui : Contrôler les permissions NTFS.

Non : Confirmer la corruption avant migration.

**Permissions NTFS correctes ?**

Oui : Réparation ciblée si tous les STOP sont levés.

Non : Analyser les ACL avant toute correction.

**Décision finale**

Réparation, migration ou escalade selon les preuves et les STOP restants.

| Action terminale                                               | Niveau de risque                                     |
| -------------------------------------------------------------- | ---------------------------------------------------- |
| Diagnostic en lecture seule sur stockage stable                | Faible                                               |
| Sauvegarde vers un support indépendant                         | Faible à moyen                                       |
| Copie sur disque présentant des erreurs                        | Moyen à élevé                                        |
| Réparation ciblée du registre ou des permissions               | Moyen                                                |
| Migration vers un nouveau profil                               | Moyen                                                |
| Poursuite des manipulations sur un disque gravement défaillant | Élevé — interdite                                    |
| Escalade vers un spécialiste                                   | Faible pour les données si les manipulations cessent |

## 5. Procédure technique de diagnostic et de récupération

### Phase A — Diagnostic en lecture seule

Autorisé sous conditions

Les commandes suivantes doivent être exécutées depuis Windows déjà démarré, sans redémarrage ni passage par WinRE.

Si des signes matériels sérieux sont constatés, interrompre les contrôles et appliquer immédiatement S2.

#### Étape A1 — Vérifier l'identité du compte concerné

**Environnement :** invite de commandes CMD normale, ouverte depuis la session temporaire.

```bat
whoami /user
```

Cette commande permet d'identifier le SID associé au compte affecté. Il faudra le comparer avec les entrées du registre ProfileList. 

*Microsoft Learn*

Le profil temporaire étant déjà identifié dans les données reçues, il n'est pas nécessaire de redemander sa confirmation à ce stade.

- **Risque :** faible.
- **Réversibilité :** non applicable, lecture seule.
- **Piège :** ne pas relever le SID depuis l'autre compte administrateur à la place du compte affecté.

#### Étape A2 — Vérifier l'état du SSD NVMe

**Environnement :** Windows PowerShell, exécuté en tant qu'administrateur depuis la session actuelle, si cela est possible sans redémarrer.

```powershell
Get-PhysicalDisk |
Format-Table FriendlyName, MediaType, HealthStatus, OperationalStatus, Size
```

Puis, si aucun signe sérieux n'est constaté :

```powershell
Get-PhysicalDisk |
Get-StorageReliabilityCounter |
Format-List
```

Ces commandes permettent de consulter les informations de santé et les compteurs de fiabilité du stockage. 

*Microsoft Learn+1*

| Résultat                         | Interprétation                                    |
| -------------------------------- | ------------------------------------------------- |
| Healthy / OK                     | Indicateurs favorables, sans garantie d'intégrité |
| Warning                          | Dégradation possible à analyser                   |
| Unhealthy                        | Suspicion importante de défaillance               |
| Erreurs de lecture non corrigées | Déclenchement de S2                               |
| Compteurs indisponibles          | État matériel non confirmé                        |

- **Risque :** faible si le SSD est stable.
- **Réversibilité :** non applicable.
- **Piège :** certains contrôleurs NVMe n'exposent pas tous les compteurs. Une valeur indisponible ne signifie pas zéro erreur.

#### Étape A3 — Vérifier BitLocker

**Environnement :** CMD administrateur.

```bat
manage-bde -status C:
```

Relever uniquement l'état du chiffrement, de la protection et du verrouillage du volume. 

*Microsoft Learn*

Cette commande ne permet pas de confirmer à elle seule que la clé de récupération est disponible.

Pour rechercher votre clé depuis un autre appareil :

- [Compte Microsoft — Clés de récupération BitLocker](https://aka.ms/myrecoverykey?utm_source=chatgpt.com)
- Vérifier les impressions ou supports externes utilisés lors de l'activation.
- Contacter l'administrateur ayant éventuellement configuré le chiffrement.

Microsoft ne peut pas recréer une clé de récupération perdue. 

*Microsoft Support*

**Ne désactivez pas BitLocker et ne communiquez jamais la clé dans cette conversation.**

- **Risque :** faible.
- **Réversibilité :** non applicable.
- **Décision :** S3 reste actif tant que la disponibilité de la clé appropriée n'est pas confirmée.

#### Étape A4 — Vérifier le contenu du profil d'origine

**Environnement :** CMD administrateur, si le stockage est stable.

```bat
dir "C:\Users\Utilisateur" /a
```

Vérifier ensuite les fichiers de la ruche :

```bat
dir "C:\Users\Utilisateur\NTUSER.DAT*" /a
```

L'option `/a` permet d'afficher également les fichiers masqués et système. 

*Microsoft Learn*

Rechercher notamment :

- Desktop ;
- Documents ;
- Pictures ;
- Downloads ;
- AppData ;
- NTUSER.DAT ;
- les journaux associés à la ruche.

**C:\Users**

TEMP 

Profil actif

Utilisateur 

Dossier d'origine présent

Desktop

Documents

Pictures

Downloads

AppData

NTUSER.DAT

Arborescence indicative : le contenu réel du dossier Utilisateur reste à vérifier.

- **Risque :** faible.
- **Réversibilité :** non applicable.
- **Piège :** si Windows propose de modifier les autorisations pour accéder au dossier, ne pas accepter. Une prise de possession ou une modification des ACL serait interdite par S1.

#### Étape A5 — Examiner ProfileList

**Environnement :** CMD administrateur.

```bat
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList" /s
```

Cette commande consulte les entrées du registre sans les modifier. 

*Microsoft Learn*

Rechercher :

- le SID du compte affecté ;
- une éventuelle clé ayant le même SID suivi de `.bak` ;
- les valeurs `ProfileImagePath` ;
- les valeurs `State` et `RefCount`, si elles existent.

Exemple hypothétique de résultat :

| Clé                 | ProfileImagePath       |
| ------------------- | ---------------------- |
| S-1-5-21-…-1001     | `C:\Users\TEMP`        |
| S-1-5-21-…-1001.bak | `C:\Users\Utilisateur` |

Une telle configuration renforcerait l'hypothèse d'un problème d'association du profil, mais ne suffirait pas à autoriser une réparation.

- **Risque :** faible.
- **Réversibilité :** non applicable.
- **Interdiction :** ne renommer, ne supprimer et ne modifier aucune clé à ce stade.

#### Étape A6 — Contrôler les permissions NTFS

**Environnement :** CMD administrateur.

```bat
icacls "C:\Users\Utilisateur"
```

```bat
icacls "C:\Users\Utilisateur\NTUSER.DAT"
```

Sans option de modification, `icacls` affiche les permissions discrétionnaires associées aux fichiers et dossiers. 

*Microsoft Learn*

Vérifier la cohérence des droits du compte affecté, de SYSTEM et des administrateurs, ainsi que l'existence éventuelle de refus d'accès.

- **Risque :** faible.
- **Réversibilité :** non applicable.
- **Piège :** ne pas utiliser `/reset`, `/grant` ou `/setowner`. Les résultats de cette inspection ne constituent pas encore une autorisation de réparation.

#### Étape A7 — Collecter les journaux d'événements

**Environnement :** Observateur d'événements, depuis la session actuelle.

**Observateur d'événements**

Journaux Windows

Application

Prioritaire

Système

Journaux des applications et services

Microsoft → Windows → User Profile Service → Operational

**Fenêtre de collecte :** 12 heures avant et 12 heures après la tentative de connexion concernée, dans la limite des événements déjà enregistrés.

Microsoft recommande d'examiner d'abord le journal Application, puis le journal opérationnel du service de profil si nécessaire. 

*Microsoft Learn*

**A. Journal Application — ProfSvc**

Dans PowerShell administrateur :

```powershell
$t = Get-Date (Read-Host "Date et heure de la connexion en echec")
$debut = $t.AddHours(-12)
$fin = $t.AddHours(12)

Get-WinEvent -FilterHashtable @{
    LogName = 'Application'
    ProviderName = 'Microsoft-Windows-User Profiles Service'
    StartTime = $debut
    EndTime = $fin
} | Format-List TimeCreated, Id, LevelDisplayName, Message
```

La recherche est limitée à la fenêtre temporelle concernée. 

*Microsoft Learn*

| ID   | Interprétation                                                |
| ---- | ------------------------------------------------------------- |
| 1511 | Windows a utilisé un profil temporaire                        |
| 1515 | Événement à contrôler concernant la mise en réserve du profil |

L'événement 1511 est documenté par Microsoft. La définition exacte du 1515 n'a pas été vérifiée dans une documentation technique officielle de référence ; son texte réel devra être examiné. 

*Microsoft Learn*

**B. Journal opérationnel — uniquement si A est insuffisant**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-User Profile Service/Operational'
    StartTime = $debut
    EndTime = $fin
} | Format-List TimeCreated, Id, LevelDisplayName, Message
```

Ne pas activer de traçage supplémentaire à ce stade.

**C. Journal Système — stockage**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    StartTime = $debut
    EndTime = $fin
} | Where-Object {
    $_.ProviderName -in
    'disk','Ntfs','Microsoft-Windows-Ntfs','volmgr'
} | Format-List TimeCreated, Id, LevelDisplayName, Message
```

**D. Journal Application — antivirus ou mise à jour**

Dans l'Observateur d'événements :

- Journal : Application.
- Période : même fenêtre de 24 heures.
- Sources : antivirus installé et `MsiInstaller`, si présent.
- Examiner en particulier les événements précédant l'échec.

Compléter, si nécessaire, avec le journal opérationnel de Windows Update sur la même période. Le nom de l'antivirus n'étant pas fourni, il n'est pas possible de préciser son fournisseur d'événements.

- **Risque :** faible sur un disque stable.
- **Réversibilité :** non applicable.

**Confidentialité :** avant de transmettre les résultats, masquer les noms d'utilisateur, de machine, de domaine, les SID complets et toute information sensible. Ne transmettre aucun mot de passe, jeton ou secret de récupération.

### Phase B — Préservation et sauvegarde des données

Autorisée sous conditions S1, S2 et S3

#### Étape B1 — Préparer le support de sauvegarde

Utiliser un disque dur externe ou un SSD externe :

- Physiquement indépendant du SSD NVMe interne.
- Disposant d'un espace libre suffisant.
- De préférence formaté en NTFS et protégé contre les accès non autorisés.
- Sans obligation de reformater un support contenant déjà des données.

Dans les commandes suivantes, `E:` représente une lettre de lecteur **donnée à titre d'exemple**, à vérifier avant exécution.

### Disque C:

SSD NVMe interne — 512 Go

Source à préserver

### Disque E:

Disque externe indépendant

Destination

Copie sans déplacement ni suppression

#### Étape B2 — Sauvegarder les données

La première priorité consiste à conserver les éventuels fichiers créés dans le profil temporaire : ils risquent de disparaître à la fermeture de la session. 

*Microsoft Support*

Si l'état du stockage ne présente pas de signe préoccupant, utiliser Robocopy depuis CMD, avec les droits nécessaires.

Créer sur le support externe un nouveau dossier vide `E:\Recup_ProfSvc`, puis effectuer les copies suivantes.

**Sauvegarde du profil temporaire :**

```bat
robocopy "C:\Users\TEMP" "E:\Recup_ProfSvc\TEMP" /E /COPY:DAT /DCOPY:DAT /XJ /SL /R:0 /W:0 /TEE /LOG:"E:\Recup_ProfSvc\TEMP.log"
```

**Sauvegarde du profil d'origine :**

```bat
robocopy "C:\Users\Utilisateur" "E:\Recup_ProfSvc\Utilisateur" /E /COPY:DAT /DCOPY:DAT /XJ /SL /R:0 /W:0 /TEE /LOG:"E:\Recup_ProfSvc\Utilisateur.log"
```

| Option       | Fonction                                             |
| ------------ | ---------------------------------------------------- |
| `/E`         | Inclure les sous-dossiers                            |
| `/COPY:DAT`  | Copier données, attributs et dates                   |
| `/DCOPY:DAT` | Préserver les attributs et dates des dossiers        |
| `/XJ`        | Exclure les jonctions                                |
| `/SL`        | Ne pas suivre les cibles des liens symboliques       |
| `/R:0`       | Aucune nouvelle tentative automatique en cas d'échec |
| `/W:0`       | Aucun délai de nouvelle tentative                    |
| `/TEE`       | Afficher les résultats                               |
| `/LOG`       | Enregistrer le journal sur le disque externe         |

Ces options sont documentées dans la référence officielle de Robocopy. 

*Microsoft Learn*

Les cibles des liens et jonctions exclues doivent être identifiées séparément si elles contiennent des données importantes.

**Ne pas utiliser les options **`/MIR`**, **`/PURGE`**, **`/MOVE`** ou **`/MOV`**.**

En présence de signes matériels modérés, cette copie complète doit être remplacée par une sauvegarde ciblée des données critiques, sans tentatives répétées. En cas de signes sérieux, aucune copie ne doit être entreprise avant une évaluation spécialisée.

#### Bloc de réversibilité — Sauvegarde

| Élément        | Description                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------- |
| État initial   | Chemins et contenu de la source, lettre et espace disponible de la destination               |
| Action         | Création d'une copie indépendante                                                            |
| Test de succès | Copie terminée, journaux analysés et fichiers lisibles                                       |
| Réversibilité  | R1 concernant la création d'une nouvelle copie externe ; aucune réparation du système source |
| Retour arrière | Interrompre la copie sans modifier ni supprimer les originaux ; conserver la copie partielle |
| Déclencheur    | Erreurs de lecture, mauvaise destination ou stockage devenant instable                       |
| Risque         | Faible à moyen, selon l'état du SSD                                                          |

Cette sauvegarde de fichiers ne constitue pas une image forensique du disque et ne garantit pas la capture de tous les éléments verrouillés, des métadonnées de sécurité ou des données applicatives.

#### Étape B3 — Vérifier la sauvegarde

### Contrôle de la sauvegarde

Non vérifiée

# 0/5

- [ ] La copie est terminée et les journaux Robocopy sont examinés.
- [ ] Aucune erreur ne concerne les données critiques ; les autres erreurs sont documentées et acceptées.
- [ ] Des documents, photos, archives et autres fichiers critiques ont été ouverts depuis la copie.
- [ ] Les éventuelles données EFS, archives protégées et leurs clés ou certificats ont été vérifiés.
- [ ] Le support de sauvegarde est indépendant du SSD interne.


S1 reste actif. Aucune réparation autorisée.

Ne cocher une condition qu'après sa vérification effective.

**Attention au chiffrement EFS :** BitLocker et EFS sont deux mécanismes distincts. La clé BitLocker ne permet pas à elle seule de récupérer les fichiers protégés par EFS.

Si des fichiers sont chiffrés avec EFS, il faut préserver les certificats et clés privées correspondants, et confirmer la possibilité de les déchiffrer avant de considérer la sauvegarde comme complète.

La commande `cipher` permet notamment d'inspecter l'état du chiffrement NTFS. 

*Microsoft Learn*

#### Étape B4 — Cas d'une restauration intégrale du système

Si l'objectif est de retrouver non seulement les documents, mais également Windows, les applications et leurs configurations, une simple copie du dossier utilisateur sera insuffisante.

Une sauvegarde système incluant les volumes critiques devra être envisagée sur un disque externe, une fois le stockage évalué et les données prioritaires préservées.

Microsoft documente notamment cet usage avec `wbadmin start backup`. 

*Microsoft Learn*

Aucune commande de création d'image utilisant VSS n'est prescrite à ce stade, compte tenu de l'état encore inconnu du SSD.

### Phase C — Réparation du profil utilisateur

### Phase actuellement bloquée

**STOP S1 et S3 actifs.**

Aucune modification du registre, des permissions ou des fichiers système n'est autorisée.

La réparation ne pourra être envisagée qu'après confirmation des conditions suivantes :

- SSD suffisamment fiable.
- Sauvegarde vérifiée.
- Clé de récupération BitLocker disponible.
- Données d'origine lisibles.
- Fichier NTUSER.DAT présent et chargeable sur une copie de travail.
- Anomalie à corriger précisément identifiée.

#### Stratégie de réparation conditionnelle

| Résultat du diagnostic                       | Orientation                                 | Réversibilité prévisionnelle |
| -------------------------------------------- | ------------------------------------------- | ---------------------------- |
| Anomalie d'association ProfileList confirmée | Correction ciblée du registre               | R1/R2 selon l'action         |
| Permissions NTFS incorrectes confirmées      | Correction ciblée des ACL                   | R2                           |
| NTUSER.DAT corrompu et non récupérable       | Évaluation de la migration                  | R2                           |
| Défaillance du SSD confirmée                 | Escalade et remplacement après récupération | Selon intervention           |
| Corruption système confirmée                 | Évaluation de DISM puis SFC                 | R3                           |

Ces orientations ne constituent pas des instructions à exécuter immédiatement.

Le test de chargement de `NTUSER.DAT` ne devra jamais être réalisé sur le fichier original. Il nécessitera une copie de travail distincte de la sauvegarde conservée, idéalement dans un environnement de test séparé.

Les étapes modifiantes feront l'objet d'un bloc complet de retour arrière lorsque les résultats du diagnostic seront disponibles.

#### Opérations suspendues

| Opération                         | Motif                            |
| --------------------------------- | -------------------------------- |
| Modification de ProfileList       | S1                               |
| Modification des permissions NTFS | S1                               |
| Réinitialisation de Windows       | Risque de perte de données       |
| Restauration système              | S1 et S3                         |
| `chkdsk /f`                       | S1 et état du SSD inconnu        |
| SFC et DISM                       | S1 et absence d'indice suffisant |
| Suppression de l'ancien profil    | Risque de perte définitive       |
| Redémarrage non indispensable     | S3                               |

## 6. Plan B — Migration vers un nouveau profil

Non autorisée actuellement

La migration vers un nouveau profil constitue une solution envisageable si la corruption de `NTUSER.DAT` est confirmée ou si la réparation échoue selon les critères S6.

Microsoft recommande la création d'un nouveau profil et la récupération des fichiers de l'ancien lorsque le profil initial est endommagé. Certaines applications et données de messagerie peuvent nécessiter une configuration ou une importation séparée. 

*Microsoft Support*

**Ancien profil**

Données à conserver

**Nouveau profil**

Environnement fonctionnel

Transfert sélectif des données

Documents, photos et données personnelles vérifiées

Paramètres applicatifs : traitement au cas par cas

Ne pas transférer la ruche NTUSER.DAT corrompue

**Conditions de déblocage :** sauvegarde vérifiée, clé BitLocker confirmée, stockage stable et confirmation de la nécessité de migrer, sans autre STOP interdisant cette opération.

## 7. Critères de réussite mesurables

### Recette technique finale

0/7

- [ ] Le profil attendu est chargé et ne pointe plus vers TEMP.
- [ ] Deux ouvertures de session consécutives réussissent.
- [ ] Aucun nouvel événement 1511 ou 1515 concernant le compte pendant ces deux connexions.
- [ ] Bureau, Documents et Images sont accessibles.
- [ ] Nombre de fichiers et tailles cohérents avec la sauvegarde ; écarts expliqués.
- [ ] Aucune donnée critique manquante.
- [ ] Sauvegarde conservée jusqu'à validation finale de l'utilisateur.


SFC et DISM : non applicables en l'état.

Incident non clôturé

Après autorisation et exécution de la réparation, le contrôle du chemin du profil se fera depuis la session du compte concerné, avec CMD :

```bat
echo %USERPROFILE%
```

Résultat attendu après réparation :

```text
C:\Users\Utilisateur
```

Après migration, le résultat devra correspondre au nouveau profil créé. 

*Microsoft Learn*

## 8. Mesures de prévention

| Mesure préventive                                          | Priorité    |
| ---------------------------------------------------------- | ----------- |
| Sauvegardes automatiques des données personnelles          | Critique    |
| Conservation sécurisée de la clé BitLocker                 | Critique    |
| Vérification périodique de la restauration des sauvegardes | Élevée      |
| Surveillance de la santé du SSD                            | Élevée      |
| Conservation d'un compte administrateur secondaire         | Élevée      |
| Éviter les arrêts forcés lorsque cela est possible         | Élevée      |
| Mise en place d'une stratégie de sauvegarde 3-2-1          | Recommandée |

### Stratégie de sauvegarde 3-2-1

# 3

**Copies**

Original + deux sauvegardes

# 2

**Supports**

Supports indépendants

# 1

**Hors site**

Copie conservée ailleurs

## 9. Sources techniques officielles

| Documentation Microsoft                                                                                                                                                                                              | Utilisation            |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| [Résoudre les problèmes des profils utilisateur avec les événements](https://learn.microsoft.com/fr-fr/troubleshoot/windows-server/user-profiles-and-logon/troubleshoot-user-profiles-events?utm_source=chatgpt.com) | Diagnostic ProfSvc     |
| [Réparer un profil utilisateur corrompu](https://support.microsoft.com/fr-fr/windows/security/identity-signin/fix-a-corrupted-user-profile?utm_source=chatgpt.com)                                                   | Migration              |
| [Rechercher votre clé de récupération BitLocker](https://support.microsoft.com/fr-fr/windows/security/encryption/find-your-bitlocker-recovery-key?utm_source=chatgpt.com)                                            | Chiffrement            |
| [Get-PhysicalDisk](https://learn.microsoft.com/en-us/powershell/module/storage/get-physicaldisk?utm_source=chatgpt.com)                                                                                              | État du stockage       |
| [Get-StorageReliabilityCounter](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter?utm_source=chatgpt.com)                                                                    | Fiabilité du SSD       |
| [reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query?utm_source=chatgpt.com)                                                                                       | Inspection du registre |
| [Robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy/?utm_source=chatgpt.com)                                                                                        | Sauvegarde             |
| [icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls?utm_source=chatgpt.com)                                                                                             | Permissions NTFS       |
| [reg load](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/reg-load?utm_source=chatgpt.com)                                                                                         | Chargement des ruches  |
| [Get-WinEvent — FilterHashtable](https://learn.microsoft.com/en-us/powershell/scripting/samples/creating-get-winevent-queries-with-filterhashtable?utm_source=chatgpt.com)                                           | Collecte des journaux  |
| [wbadmin start backup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-start-backup?utm_source=chatgpt.com)                                                                 | Sauvegarde système     |

Certaines références relatives au diagnostic ProfSvc concernent Windows Server ou Azure. Elles documentent des mécanismes communs à Windows, mais ne justifient pas l'application automatique de leurs procédures de réparation à Windows 11.

## Conclusion de l'ingénieur Support IT N2

### État final du ticket d'incident

Diagnostic du profil temporaire

Établi

Cause racine

À confirmer

Potentiel de récupération

Favorable sous réserve

Sauvegarde vérifiée

Non

Réparation autorisée

Non

**Statut : STOP — Incident ouvert**

La présence du dossier d'origine est encourageante, mais ne garantit ni l'intégrité ni la récupération complète des données.

Dans cette simulation, aucune commande n'a réellement été exécutée sur le poste affecté. Les résultats restent donc à collecter, et aucune récupération effective ne peut encore être déclarée.

**Prochaine intervention : confirmer la disponibilité de la clé BitLocker, évaluer la santé du SSD et préserver les données avant toute réparation.**
