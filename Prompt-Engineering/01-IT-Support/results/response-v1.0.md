# Rapport d’intervention technique — INC-001

> Simulation pédagogique — Rapport fourni par l’utilisateur, remis en forme pour GitHub. Les recommandations d’origine sont conservées ; les références dont les liens n’ont pas été copiés restent sous leur libellé d’origine.

## 1. Analyse du diagnostic

### 1.1. Faits établis

- Windows charge actuellement le profil C:\Users\TEMP.
- Le dossier du profil habituel C:\Users\Utilisateur existe toujours.
- L'incident est survenu après un arrêt forcé.
- BitLocker est activé.
- Aucune sauvegarde récente n'est disponible.
- Un autre compte administrateur est accessible.

Diagnostic confirmé : Windows a ouvert une session avec un profil temporaire à la place du profil habituel.

Cela explique l'apparence d'un ordinateur réinitialisé et l'absence apparente des fichiers personnels sur le Bureau.

Cependant, la présence du dossier d'origine ne permet pas encore de garantir l'intégrité de son contenu. Microsoft confirme également que les fichiers créés dans une session temporaire risquent d'être perdus lors de la déconnexion.

*Microsoft Support*

### 1.2. Hypothèses classées par probabilité

| Rang | Hypothèse | Probabilité estimée | Test de confirmation |
| --- | --- | --- | --- |
| 1 | Association du profil incorrecte dans le registre, notamment clé SID .bak | Forte | Examiner ProfileList |
| 2 | Corruption de NTUSER.DAT | Forte | Examiner les journaux ProfSvc et vérifier la ruche utilisateur |
| 3 | Échec transitoire de chargement du profil | Moyenne | Tester une nouvelle connexion après sauvegarde |
| 4 | Erreur du système de fichiers NTFS | Moyenne | Examiner les événements disque et NTFS |
| 5 | Permissions NTFS incorrectes | Faible à moyenne | Examiner les droits du dossier personnel |
| 6 | Défaillance du SSD NVMe | Faible à moyenne | Examiner les indicateurs de santé du SSD |

Ce classement est provisoire : il ne repose pas sur des résultats de tests déjà obtenus.

### 1.3. Informations complémentaires nécessaires

Trois questions ciblées :

1. La clé de récupération BitLocker est-elle disponible ?
2. Un support de stockage externe disposant d'un espace suffisant est-il disponible ?
3. Quels sont les résultats de l'inspection de ProfileList et des journaux User Profile Service ?
En attendant les réponses, la procédure suivante reste applicable sous réserve de respecter les conditions de sécurité indiquées.

## 2. Procédure de diagnostic et de récupération

### Phase A — Diagnostic non destructif

**Risque faible**

#### Étape A1 — Confirmer le profil chargé et relever le SID

Dans l'invite de commandes (CMD) de la session temporaire :

```bat
echo %USERPROFILE%
whoami
whoami /user
```

Résultat attendu pour la première commande, selon le jeu de données :

```text
C:\Users\TEMP
```

Le SID (identifiant de sécurité) permettra d'identifier précisément le compte concerné dans le registre.

Important : copier sur un support externe tout fichier créé ou modifié dans la session temporaire avant de se déconnecter.

Fermer ensuite cette session et ouvrir celle de l'autre administrateur disponible.

#### Étape A2 — Vérifier BitLocker

Dans CMD en tant qu'administrateur :

```bat
manage-bde -status C:
manage-bde -protectors -get C:
```

Vérifier :

- L'état du chiffrement.
- L'état de la protection.
- La disponibilité d'une clé de récupération correspondant au lecteur.

Ne pas communiquer les 48 chiffres de cette clé à une IA et ne pas les intégrer au rapport d'intervention.

Il est inutile de désactiver BitLocker pour effectuer le diagnostic courant.

*Microsoft Learn+1*

#### Étape A3 — Vérifier la présence des données personnelles

Dans CMD administrateur :

```bat
dir "C:\Users" /a
dir "C:\Users\Utilisateur" /a
dir "C:\Users\Utilisateur\Desktop" /a
dir "C:\Users\Utilisateur\Documents" /a
```

Ces commandes permettent de vérifier si les fichiers d'origine sont encore accessibles.

Ne pas déplacer, supprimer ou renommer les dossiers.

#### Étape A4 — Examiner le registre ProfileList

Dans CMD administrateur :

```bat
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList" /s
```

Rechercher :

- Le SID relevé à l'étape A1.
- Une éventuelle clé portant le suffixe .bak.
- La valeur ProfileImagePath.
- Les valeurs State et RefCount, si elles existent.

**Exemple hypothétique de résultat — non confirmé pour INC-001**

ProfileList

```text
S-1-5-21-…-1001
ProfileImagePath = C:\Users\TEMP

S-1-5-21-…-1001.bak
ProfileImagePath = C:\Users\Utilisateur
```

Si cette configuration est observée, l'hypothèse d'un problème d'association du profil dans le registre devient particulièrement pertinente.

#### Étape A5 — Examiner les journaux d'événements

Dans CMD :

```bat
eventvwr.msc
```

Examiner :

- Journaux Windows → Application.
- Journaux Windows → Système.
- Journaux des applications et services → Microsoft → Windows → User Profile Service → Operational.

| ID d'événement à rechercher | Signification possible |
| --- | --- |
| 1500 | Échec de chargement du profil |
| 1508 | Difficulté de chargement du registre utilisateur |
| 1509 | Erreur d'accès ou de copie de fichiers du profil |
| 1511 | Ouverture d'un profil temporaire |
| 1515 | Sauvegarde du profil par Windows |

Analyser le texte complet des événements, leur date et les éventuels codes d'erreur associés avant de conclure.

Microsoft recommande notamment d'examiner les avertissements et erreurs de ce service ainsi que son journal opérationnel.

*Microsoft Learn*

Il est également possible de collecter les événements récents dans PowerShell administrateur :

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Application'
    ID = 1500,1508,1509,1511,1515
} -MaxEvents 30 |
Format-List TimeCreated,Id,ProviderName,Message
```

#### Étape A6 — Contrôler les permissions NTFS et l'état du SSD

Dans CMD administrateur :

```bat
icacls "C:\Users\Utilisateur"
icacls "C:\Users\Utilisateur\NTUSER.DAT"
```

Dans PowerShell administrateur :

```powershell
Get-PhysicalDisk |
Select-Object FriendlyName,MediaType,HealthStatus,OperationalStatus
```

```powershell
Get-PhysicalDisk |
Get-StorageReliabilityCounter |
Format-List
```

Ces commandes permettent notamment d'examiner les indicateurs de fiabilité disponibles pour le support de stockage.

*Microsoft Learn+1*

Un état Healthy ne garantit toutefois pas l'absence de panne.

Point d'arrêt : en présence d'erreurs matérielles importantes, de déconnexions du SSD ou d'erreurs de lecture répétées, interrompre les diagnostics ordinaires et privilégier une image de récupération réalisée par un spécialiste.

### Phase B — Sauvegarde préventive

**Risque faible si le SSD est stable**

#### Étape B1 — Sauvegarder le profil d'origine

Pour la simulation, on suppose qu'un disque externe NTFS chiffré, suffisamment dimensionné, utilise la lettre E:. Cette lettre doit être vérifiée avant l'exécution.

Dans CMD administrateur :

```bat
mkdir "E:\Backup_INC-001"
```

```bat
robocopy "C:\Users\Utilisateur" "E:\Backup_INC-001\Utilisateur" /E /COPY:DAT /DCOPY:DAT /XJ /SL /ZB /R:1 /W:2 /LOG:"E:\Backup_INC-001\backup.log" /TEE
```

Immédiatement après la copie :

```bat
echo %ERRORLEVEL%
```

| Paramètre | Fonction |
| --- | --- |
| /E | Copie des sous-dossiers |
| /COPY:DAT | Conservation des données, attributs et dates |
| /DCOPY:DAT | Conservation des informations des dossiers |
| /XJ | Exclusion des jonctions |
| /SL | Copie des liens symboliques sans suivre leur cible |
| /ZB | Copie redémarrable avec recours au mode sauvegarde si nécessaire |
| /R:1 | Limitation des nouvelles tentatives |
| /LOG | Conservation d'un journal de copie |

Ne pas utiliser les paramètres /MIR, /PURGE ou /MOVE, qui pourraient entraîner des suppressions.

Un code de retour Robocopy supérieur ou égal à 8 indique au moins un échec de copie.

*Microsoft Learn*

Cette copie constitue une sauvegarde de fichiers, pas une image complète du système. Les éventuels fichiers chiffrés par EFS, données situées hors du profil et fichiers verrouillés nécessitent une prise en charge spécifique.

#### Étape B2 — Vérifier la sauvegarde

- [ ] Examiner le fichier backup.log.
- [ ] Vérifier l'absence de fichiers en échec.
- [ ] Investiguer les éventuelles différences signalées.
- [ ] Comparer les dossiers et les tailles des fichiers.
- [ ] Ouvrir les documents, images et fichiers professionnels prioritaires.
- [ ] Comparer les empreintes des fichiers critiques.

Exemple de vérification avec PowerShell :

```powershell
Get-FileHash "C:\Users\Utilisateur\Documents\rapport.docx"
Get-FileHash "E:\Backup_INC-001\Utilisateur\Documents\rapport.docx"
```

rapport.docx est un nom de fichier fictif à remplacer par un fichier existant.

Les deux empreintes SHA-256 doivent être identiques.

#### Étape B3 — Exporter le registre

Dans CMD administrateur :

```bat
reg export "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList" "E:\Backup_INC-001\ProfileList_avant.reg"
```

Vérifier que le fichier .reg existe et contient les clés concernées. La commande reg export est prévue pour exporter une branche du registre avec ses valeurs et sous-clés.

*Microsoft Learn*

Aucune réparation ne doit commencer avant la validation de la sauvegarde.

### Phase C — Réparation ciblée

#### Étape C1 — Tester une nouvelle connexion

**Risque faible après sauvegarde**

Une fois les données sauvegardées et la clé BitLocker disponible :

1. Redémarrer normalement l'ordinateur.
2. Ouvrir la session du compte habituel.
3. Vérifier le profil chargé avec :

```bat
echo %USERPROFILE%
```

Si le résultat est C:\Users\Utilisateur et que les données sont accessibles, poursuivre directement vers les vérifications finales.

#### Étape C2 — Corriger une association de profil .bak

**Risque moyen**

Cette intervention est conditionnelle. Elle ne s'applique que lorsque :

- Le SID du compte concerné a été confirmé.
- La clé .bak correspond au profil d'origine.
- La clé sans .bak, si présente, correspond au profil temporaire.
- L'utilisateur concerné est déconnecté et son profil n'est pas chargé.
- La sauvegarde des données et l'export du registre sont vérifiés.

Depuis la session de l'autre administrateur, ouvrir PowerShell 64 bits en tant qu'administrateur.

Vérifier l'état du profil :

```powershell
Get-CimInstance Win32_UserProfile |
Select-Object SID,LocalPath,Loaded
```

Si deux clés correspondant exactement au même SID sont présentes, la procédure consiste à préserver la clé temporaire sous un autre nom et à retirer le suffixe .bak de la clé d'origine.

**Avant**

```text
 SID
C:\Users\TEMP
 SID.bak
C:\Users\Utilisateur
```

**Après**

```text
 SID.inc001-old
Ancienne clé préservée
 SID
C:\Users\Utilisateur
```

Commandes PowerShell, à adapter au SID effectivement relevé :

```powershell
$sid = Read-Host "Saisir le SID verifie du compte"

$base = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList'

Get-ItemProperty "$base\$sid"
Get-ItemProperty "$base\$sid.bak"
```

Après validation manuelle des deux chemins et confirmation que le nom de destination est libre, exécuter séparément :

```powershell
Rename-Item -LiteralPath "$base\$sid" `
-NewName "$sid.inc001-old" -ErrorAction Stop
```

```powershell
Rename-Item -LiteralPath "$base\$sid.bak" `
-NewName "$sid" -ErrorAction Stop
```

Contrôler ensuite les valeurs du profil réassocié :

```powershell
Get-ItemProperty "$base\$sid" |
Select-Object ProfileImagePath,State,RefCount
```

Lorsque le diagnostic confirme que les valeurs existantes State et RefCount doivent être réinitialisées, et uniquement lorsque le profil est déchargé, leur réinitialisation peut être envisagée :

```powershell
Set-ItemProperty -LiteralPath "$base\$sid" `
-Name State -Value 0
```

```powershell
Set-ItemProperty -LiteralPath "$base\$sid" `
-Name RefCount -Value 0
```

Ne pas créer automatiquement les valeurs absentes.

Cette manipulation du registre est une solution conditionnelle rapportée sur Microsoft Q&A ; elle ne constitue pas un correctif universel officiellement validé pour tous les incidents Windows 11 25H2.

*Microsoft Q&A*

Si aucune clé .bak n'existe, si les chemins ne correspondent pas ou si une commande échoue, arrêter cette procédure.

En cas de retour arrière, examiner les clés présentes, inverser les renommages lorsque cela est possible et restaurer les valeurs d'origine à partir de l'export. Une simple importation du fichier .reg ne supprime pas automatiquement les nouvelles clés créées.

#### Étape C3 — Traiter une erreur NTFS éventuelle

**Risque moyen à élevé**

Si les journaux indiquent des anomalies du système de fichiers et que le SSD est stable, effectuer un contrôle depuis CMD administrateur :

```bat
chkdsk C:
```

Si des erreurs logiques nécessitant une correction sont confirmées, après sauvegarde et validation humaine :

```bat
chkdsk C: /f
```

Windows pourra proposer de programmer la réparation au prochain redémarrage.

La première commande effectue un contrôle sans correction, tandis que /f peut modifier le système de fichiers pour corriger ses erreurs.

*Microsoft Learn*

Ne pas lancer systématiquement chkdsk /r sur le SSD. En cas de suspicion de panne matérielle, privilégier la récupération des données avant ces opérations.

#### Précautions en environnement WinRE

Si Windows ne démarre plus et qu'une intervention depuis l'environnement de récupération devient nécessaire :

```bat
diskpart
list volume
exit
```

Vérifier les lettres des partitions et leur état avec :

```bat
manage-bde -status
```

La partition Windows peut être identifiée par une lettre différente de C:. Ne pas exécuter de commande de réparation avant d'avoir identifié et, si nécessaire, déverrouillé le lecteur concerné.

## 3. Plan B — Migration vers un nouveau profil

**Risque moyen**

Si le profil reste inutilisable, notamment en cas de corruption de NTUSER.DAT non résolue, créer un nouveau profil utilisateur.

Cette approche correspond à la solution de migration recommandée par Microsoft pour un profil utilisateur corrompu.

*Microsoft Support*

### Procédure

1. Créer un nouveau compte local depuis CMD administrateur :

```bat
net user Utilisateur_REC * /add
```

L'astérisque permet de saisir le mot de passe sans l'inscrire directement dans la commande.

2. Ouvrir une première session avec le nouveau compte afin que Windows crée son profil.
3. Vérifier le chemin réel du nouveau profil avec echo %USERPROFILE%.
4. Copier les données personnelles depuis la sauvegarde vers les dossiers correspondants.

| Données | Action |
| --- | --- |
| Bureau | Copier |
| Documents | Copier |
| Images | Copier |
| Téléchargements | Copier |
| Musique et vidéos | Copier |
| Données Outlook et navigateurs | Migrer et vérifier individuellement |
| AppData | Migrer uniquement les éléments nécessaires |
| NTUSER.DAT | Ne pas restaurer dans le nouveau profil |
| UsrClass.dat | Ne pas restaurer dans le nouveau profil |

5. Reconfigurer les applications.
6. Vérifier les permissions, l'accès aux données et les paramètres de sécurité.
7. Conserver l'ancien compte, son dossier personnel et la sauvegarde jusqu'à la validation définitive.

## 4. Critères de réussite

### Checklist de clôture INC-001

0/9

- [ ] Le compte habituel ou le nouveau compte validé ouvre une session normale.
- [ ] Aucun profil temporaire n'est chargé.
- [ ] Les fichiers personnels sont présents et lisibles.
- [ ] Les applications essentielles fonctionnent.
- [ ] Les nouveaux fichiers persistent après déconnexion.
- [ ] Deux redémarrages normaux sont effectués avec succès.
- [ ] Aucune nouvelle erreur de chargement du profil n'est constatée.
- [ ] La sauvegarde externe est vérifiée et conservée.
- [ ] BitLocker reste actif et sa clé de récupération est disponible.

**Incident non clôturé**

## 5. Mesures de prévention

- Mettre en place une stratégie de sauvegarde 3-2-1.
- Tester régulièrement la restauration des sauvegardes.
- Éviter les arrêts forcés.
- Conserver la clé de récupération BitLocker dans un emplacement sécurisé.
- Envisager la synchronisation des dossiers personnels avec OneDrive, sans la considérer comme un substitut à une sauvegarde indépendante.
- Surveiller périodiquement l'état du SSD.
- Maintenir Windows et les pilotes à jour.
- Disposer d'un compte administrateur de secours sécurisé.

## 6. Synthèse des risques

| Intervention | Risque pour les données |
| --- | --- |
| Lecture du registre | Faible |
| Consultation des journaux | Faible |
| Sauvegarde sur disque externe, SSD stable | Faible |
| Export du registre | Faible |
| Modification de ProfileList | Moyen |
| Migration vers un nouveau profil | Moyen |
| Réparation NTFS sur disque suspect | Élevé |
| Suppression du profil sans sauvegarde | Élevé |

## 7. Conclusion du rapport d'intervention

| Élément | Conclusion |
| --- | --- |
| Diagnostic initial | Chargement d'un profil temporaire |
| Cause racine | Non confirmée |
| Récupération des données | Potentiellement possible |
| Restauration système | Non prioritaire |
| Solution privilégiée | Sauvegarde suivie d'une réparation ciblée |
| Solution alternative | Migration vers un nouveau profil |
| Statut du ticket | En cours de diagnostic |

Recommandation finale du support IT niveau 2 : préserver les données, confirmer la cause exacte de l'échec du service ProfSvc, puis sélectionner la réparation la moins risquée.

Aucun résultat de commande, aucune présence de clé .bak et aucune réussite de réparation ne sont considérés comme acquis dans cette simulation. Le ticket INC-001 reste ouvert jusqu'à l'obtention et à la validation de ces résultats.
