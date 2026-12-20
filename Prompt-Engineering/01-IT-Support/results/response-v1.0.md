# TP n°1 — AI-Assisted IT Support

> Note d’archivage : réponse V1.0 transmise en Markdown, mise en forme harmonisée ; schéma de décision transcrit depuis la capture originale. Les références sans URL ont été conservées telles quelles.

## Rapport d'intervention technique — INC-001

Référence

**INC-001**

Incident

**Défaillance du service ProfSvc**

Niveau de support

**L2**

Priorité proposée

P2 – Élevée

Risque de perte de données

Élevé

Statut

Diagnostic en cours

## 1. Analyse du contexte technique

| Caractéristique             | Information collectée  |
| --------------------------- | ---------------------- |
| Système                     | Windows 11 Pro 25H2    |
| Type de compte              | Local                  |
| Poste                       | Ordinateur portable    |
| Stockage                    | SSD NVMe 512 Go        |
| BitLocker                   | Activé                 |
| Synchronisation OneDrive    | Non                    |
| Sauvegarde disponible       | Non                    |
| Autre compte administrateur | Disponible             |
| Événement déclencheur       | Arrêt forcé du PC      |
| Profil chargé               | `C:\Users\TEMP`        |
| Profil habituel             | `C:\Users\Utilisateur` |
| Dossier d'origine           | Toujours présent       |
| Registre ProfileList        | Non vérifié            |
| Journaux d'événements       | Non collectés          |

### Diagnostic préliminaire

**Windows a chargé un profil utilisateur temporaire au lieu du profil habituel.**

La présence de l'ancien dossier utilisateur est encourageante : les données pourraient toujours être présentes sur le SSD. Toutefois, leur intégrité et leur accessibilité restent à vérifier.

## 2. Hypothèses classées par probabilité

| Hypothèse                                                               | Probabilité estimée | Test de confirmation                        |
| ----------------------------------------------------------------------- | ------------------- | ------------------------------------------- |
| Chargement d'un profil temporaire                                       | Confirmé            | Vérifier `%USERPROFILE%`                    |
| Association incorrecte du profil dans le registre, notamment clé `.bak` | Élevée              | Examiner `ProfileList`                      |
| Corruption de `NTUSER.DAT`                                              | Possible            | Analyser les événements ProfSvc             |
| Erreur du système de fichiers NTFS                                      | Possible            | Contrôler les événements disque et NTFS     |
| Permissions NTFS incorrectes                                            | Possible            | Examiner les ACL du dossier                 |
| Défaillance matérielle du SSD                                           | À investiguer       | Vérifier les indicateurs de santé du disque |

Ces probabilités sont des estimations qualitatives, et non des résultats de tests.

### Trois informations complémentaires à obtenir

1. Les documents habituels sont-ils visibles et lisibles dans `C:\Users\Utilisateur` ?
2. Un disque externe disposant d'un espace suffisant est-il disponible pour la sauvegarde ?
3. La clé de récupération BitLocker est-elle accessible ?

En attendant ces réponses, voici le plan provisoire d'intervention.

## 3. Procédure de diagnostic et de récupération

1. Confirmer le chargement du profil temporaire.
2. Vérifier BitLocker et l'état du stockage.
3. Sauvegarder les données sur un support externe.
4. Analyser le registre et les journaux Windows.
5. Appliquer la réparation adaptée au diagnostic.
6. Vérifier l'intégrité des données et la stabilité du profil.

### Étape 1 — Confirmer le profil temporaire

Risque faible

**Environnement :** session utilisateur actuellement ouverte, invite de commandes CMD.

```bat
echo %USERPROFILE%
```

Résultat attendu selon les informations communiquées :

```text
C:\Users\TEMP
```

Identifier également le SID (Security Identifier) du compte :

```bat
whoami /user
```

Vérifier la présence de l'ancien profil :

```bat
dir C:\Users /a
```

**Attention :** avant de fermer cette session, sauvegarder sur un support externe tous les nouveaux documents créés dans le profil temporaire. Windows peut les perdre lors de la déconnexion. 

*Microsoft Support*

### Étape 2 — Vérifier BitLocker et l'état du SSD

Risque faible

Après avoir sauvegardé les nouveaux fichiers du profil temporaire, ouvrir une session avec l'autre compte administrateur disponible.

Dans CMD en tant qu'administrateur :

```bat
manage-bde -status C:
```

Vérifier les protecteurs BitLocker :

```bat
manage-bde -protectors -get C:
```

La clé de récupération, si elle est affichée, doit être conservée dans un emplacement sécurisé distinct de l'ordinateur. Ne pas la communiquer dans le ticket d'incident ni à une IA. 

*Microsoft Learn+1*

Dans PowerShell en tant qu'administrateur :

```powershell
Get-PhysicalDisk |
Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus
```

Un résultat `Healthy` est rassurant, mais ne garantit pas l'absence de défaillance.

Si des erreurs matérielles, des blocages importants ou des erreurs de lecture apparaissent, interrompre les réparations et envisager une récupération spécialisée ou une image du disque.

### Étape 3 — Sauvegarder les données personnelles

Risque faible si le SSD est stable

Connecter un disque externe disposant d'un espace suffisant, idéalement chiffré et formaté en NTFS.

Pour cette simulation, je suppose que sa lettre est `E:`. Il faut impérativement le vérifier avant l'exécution.

Dans CMD administrateur :

```bat
mkdir "E:\INC-001"
```

```bat
robocopy "C:\Users\Utilisateur" "E:\INC-001\Utilisateur" /E /XJ /SL /COPY:DAT /DCOPY:DAT /R:1 /W:1 /LOG:"E:\INC-001\sauvegarde.log"
```

```bat
echo %ERRORLEVEL%
```

**Explication des paramètres :**

| Paramètre   | Fonction                                              |
| ----------- | ----------------------------------------------------- |
| `/E`        | Copie les sous-dossiers, y compris les dossiers vides |
| `/XJ`       | Exclut les points de jonction                         |
| `/SL`       | Évite de suivre les liens symboliques                 |
| `/COPY:DAT` | Copie les données, attributs et dates                 |
| `/R:1`      | Limite les nouvelles tentatives                       |
| `/W:1`      | Définit l'attente entre les tentatives                |
| `/LOG`      | Enregistre le compte rendu de sauvegarde              |

Un code de retour Robocopy supérieur ou égal à 8 indique au moins un échec de copie. Les codes inférieurs doivent également être interprétés et le journal vérifié. 

*Microsoft Learn+1*

**Contrôles obligatoires avant de poursuivre :**

- Vérifier les fichiers et dossiers sauvegardés.
- Consulter le journal Robocopy et résoudre les éventuelles erreurs.
- Ouvrir plusieurs documents directement depuis le disque externe.
- Vérifier les données importantes, notamment les archives de messagerie.
- Vérifier les éventuels fichiers chiffrés avec EFS et les données protégées par le compte d'origine.

Ne pas utiliser les paramètres `/MIR`, `/MOV` ou `/MOVE` pour cette opération de sauvegarde.

### Étape 4 — Analyser les journaux d'événements

Risque faible

Ouvrir l'Observateur d'événements :

```bat
eventvwr.msc
```

Accéder à :

**Journaux Windows → Application**

Rechercher les événements du service de profil utilisateur.

| ID d'événement | Signification indicative                               |
| -------------- | ------------------------------------------------------ |
| 1500           | Échec de chargement du profil                          |
| 1502           | Impossible de charger le profil local                  |
| 1508           | Difficulté de chargement du registre utilisateur       |
| 1509           | Erreur de copie d'un fichier du profil                 |
| 1511           | Utilisation d'un profil temporaire                     |
| 1515           | Profil sauvegardé par Windows à la suite d'un incident |

Collecte complémentaire dans PowerShell administrateur :

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Application'
    ID = 1500,1502,1508,1509,1511,1515
    StartTime = (Get-Date).AddDays(-7)
} -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, ProviderName, Message |
Format-List
```

Lire le message détaillé et vérifier sa source avant d'en tirer une conclusion.

### Étape 5 — Examiner le registre Windows

Risque faible en lecture seule

Depuis CMD administrateur :

```bat
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList" /s
```

Ou ouvrir l'éditeur de registre :

```bat
regedit
```

Naviguer jusqu'à :

```text
HKEY_LOCAL_MACHINE
 └─ SOFTWARE
    └─ Microsoft
       └─ Windows NT
          └─ CurrentVersion
             └─ ProfileList
```

Rechercher le SID précédemment identifié et examiner la valeur `ProfileImagePath`.

**Exemple simulé de résultat possible**

**S-1-5-21-…-1001**

ProfileImagePath : C:\Users\TEMP

Profil temporaire

**S-1-5-21-…-1001.bak**

ProfileImagePath : C:\Users\Utilisateur

Profil d'origine

Si cette configuration est effectivement constatée, l'hypothèse d'une association incorrecte du profil dans le registre devient fortement plausible.

## 4. Réparation conditionnelle

### Scénario A — Une clé `.bak` correspondant exactement au compte est présente

Risque moyen

Prérequis : sauvegarde vérifiée, clé BitLocker disponible, compte concerné déconnecté et aucune indication de défaillance du SSD.

Exporter le registre depuis CMD administrateur :

```bat
reg export "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList" "E:\INC-001\ProfileList.reg"
```

Vérifier que l'export a réussi. Microsoft recommande de sauvegarder le registre avant toute modification directe. 

*Microsoft Learn*

Dans `regedit`, uniquement si les deux clés correspondent au même SID et aux chemins attendus :

1. Renommer la clé sans `.bak` en ajoutant un suffixe `.old` libre.
2. Renommer la clé d'origine en retirant l'extension `.bak`.
3. Vérifier que `ProfileImagePath` pointe vers `C:\Users\Utilisateur`.
4. Dans la clé restaurée, examiner `State` et `RefCount`. Si elles sont présentes et que le profil est bien déchargé, leur remise à zéro peut faire partie de cette réparation.
5. Conserver les anciennes entrées.
6. Redémarrer normalement et tester la connexion.

Cette technique est notamment décrite dans la communauté Microsoft Q&A. Elle n'est cependant pas une réparation universelle garantie. 

*Microsoft Q&A*

En l'absence de la configuration exacte décrite, ne pas effectuer cette modification.

### **Scénario B — Corruption probable de **`NTUSER.DAT`

Risque moyen

Vérifier sa présence :

```bat
dir "C:\Users\Utilisateur\NTUSER.DAT" /a
```

La présence du fichier ne prouve pas qu'il est intact.

Si les journaux confirment une corruption du registre utilisateur et que le chargement échoue toujours, privilégier la migration vers un nouveau profil plutôt que le remplacement hasardeux de `NTUSER.DAT`.

### Scénario C — Erreur de permissions NTFS

Risque moyen

Examiner les permissions :

```bat
icacls "C:\Users\Utilisateur"
```

Comparer le SID du compte et les autorisations existantes.

Ne pas exécuter de réinitialisation récursive des permissions ou de prise de possession systématique sans avoir identifié précisément l'anomalie.

### Scénario D — Erreur du système de fichiers

Risque élevé lors de la réparation

Après sauvegarde vérifiée et en l'absence d'indication de panne matérielle, lancer un contrôle sans option de réparation :

```bat
chkdsk C:
```

Si des erreurs logiques nécessitant une correction sont confirmées :

```bat
chkdsk C: /f
```

Windows pourra demander de planifier l'opération au prochain redémarrage. L'option `/f` modifie le système de fichiers : elle ne doit pas être exécutée prématurément. 

*Microsoft Learn*

## 5. Plan B — Migration vers un nouveau profil

Risque moyen

Si le profil reste inutilisable, Microsoft recommande de créer un nouveau compte puis d'y transférer les fichiers personnels de l'ancien profil. 

*Microsoft Support*

### Procédure

1. Créer un nouveau compte local, par exemple `Utilisateur_Recup`.
2. Ouvrir une première session afin que Windows initialise son profil.
3. Fermer cette session.
4. Depuis le compte administrateur de maintenance, copier les données personnelles vérifiées vers le nouveau profil.
5. Vérifier les permissions, les applications et les données restaurées.

Dossiers à récupérer en priorité :

- Bureau
- Documents
- Téléchargements
- Images
- Vidéos
- Musique
- Favoris et archives de messagerie

Ne pas recopier indistinctement `NTUSER.DAT`, `UsrClass.dat` ou l'intégralité d'`AppData`, sous peine de réintroduire des éléments corrompus.

Conserver l'ancien profil, même après une migration réussie, jusqu'à validation complète par l'utilisateur.

### Recours exceptionnel à WinRE

En cas d'impossibilité d'ouvrir une session administrateur, l'environnement de récupération Windows peut être utilisé.

Dans son invite de commandes :

```bat
diskpart
list volume
exit
```

Vérifier les lettres de lecteurs, puis :

```bat
manage-bde -status
```

Si le volume Windows, identifié par exemple comme `D:`, est verrouillé :

```bat
manage-bde -unlock D: -RecoveryPassword CLE-DE-48-CHIFFRES
```

Remplacer le texte indicatif par la véritable clé de récupération, sans la divulguer. 

*Microsoft Learn*

## 6. Arbre décisionnel de résolution

> Transcription du schéma figurant dans la capture originale (absent de la copie Markdown).

```text
Profil temporaire confirmé
          ↓
Sauvegarde vérifiée
          ↓
Analyse du registre et des logs
          ├── Clé .bak correspondante : réparation ciblée
          └── Corruption ou autre cause : diagnostic / nouveau profil
          ↓ (les deux branches)
Test de connexion
          ├── Succès : validation
          └── Échec : plan B / escalade
```

## 7. Critères de réussite

**Checklist de validation**

0/7

- [ ] Le compte utilisateur s'ouvre normalement.
- [ ] Le profil chargé n'est plus C:\Users\TEMP.
- [ ] Les documents personnels sont accessibles et intacts.
- [ ] Les applications principales fonctionnent.
- [ ] Aucun nouvel événement ProfSvc critique n'est observé.
- [ ] La connexion reste fonctionnelle après plusieurs redémarrages normaux.
- [ ] Une sauvegarde complète et vérifiée est disponible.


Incident non clôturé — contrôles en attente.

## 8. Mesures préventives

- Mettre en place une stratégie de sauvegarde 3-2-1.
- Éviter les arrêts forcés de l'ordinateur.
- Surveiller périodiquement l'état du SSD.
- Conserver la clé de récupération BitLocker en lieu sûr.
- Maintenir un compte administrateur de secours.
- Tester régulièrement la restauration des sauvegardes.

## 9. Conclusion du technicien Support IT L2

| Élément                  | Conclusion                        |
| ------------------------ | --------------------------------- |
| Diagnostic préliminaire  | Chargement d'un profil temporaire |
| Cause racine             | Non encore confirmée              |
| Récupération des données | Potentiellement possible          |
| Réinstallation Windows   | Non recommandée à ce stade        |
| Action prioritaire       | Sauvegarde externe vérifiée       |
| Statut INC-001           | Ouvert                            |

**Décision technique :** ne lancer ni restauration système, ni réinitialisation de Windows, ni modification du registre avant la sécurisation des données.

Cette intervention reste une simulation : aucune commande n'a réellement été exécutée et la priorité P2 proposée devra être adaptée aux règles de gestion des incidents de l'entreprise.

**Prochaine étape du TP :** collecter le résultat de `ProfileList` et les événements ProfSvc afin de déterminer le scénario de réparation approprié.
