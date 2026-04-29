# 🗂️ SharePoint Online — Sites, Bibliothèques, Droits & Offboarding

![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-SharePoint%20Online-0078D4?style=flat-square&logo=microsoft-sharepoint&logoColor=white)
![Graph API](https://img.shields.io/badge/Graph%20API-PowerShell-00BCF2?style=flat-square&logo=microsoft&logoColor=white)
![Auteur](https://img.shields.io/badge/Auteur-Moez%20L'Agha-green?style=flat-square)
![MTC Computing](https://img.shields.io/badge/MTC%20Computing-Consultant%20IT%20%26%20Formateur-orange?style=flat-square)

> **Sites · Bibliothèques · Héritage des droits · Offboarding propriétaire · Graph API**
>
> Complément au Guide Administration Microsoft 365 — Édition 2025-2026.
> Référentiel opérationnel pour les administrateurs M365, IT Pros et consultants infrastructure.

---

## 📋 Table des matières

1. [Types de Sites SharePoint Online](#1-types-de-sites-sharepoint-online)
2. [Bibliothèques de Documents — Recherche et Droits](#2-bibliothèques-de-documents--recherche-et-droits)
3. [Héritage des Droits — Gestion et Audit](#3-héritage-des-droits--gestion-et-audit)
4. [Départ d'un Collaborateur Propriétaire de Site](#4-départ-dun-collaborateur-propriétaire-de-site)
5. [Partages Actifs — Audit et Nettoyage](#5-partages-actifs--audit-et-nettoyage)

---

## 1. Types de Sites SharePoint Online

### 1.1 Communication Sites vs Team Sites — Comparatif

SharePoint Online propose deux architectures de sites fondamentalement différentes. Confondre les deux entraîne des erreurs de gouvernance et de droits.

| Critère | Site de Communication | Site Teams (connecté à un groupe) |
|---|---|---|
| **Objectif** | Diffuser de l'information vers un large public (lecture) | Collaborer au sein d'une équipe restreinte (édition) |
| **Création** | SharePoint Admin Center ou PnP/Graph API | Automatiquement à la création d'une équipe Teams |
| **Lié à un groupe Azure AD** | Non — site autonome | Oui — groupe Microsoft 365 obligatoire |
| **Gestion des membres** | Via groupes SharePoint ou Azure AD | Via le groupe Microsoft 365 (Teams/Outlook/Azure AD) |
| **Accès par défaut** | Tout le tenant peut consulter (Visitors = Everyone except external) | Restreint aux membres du groupe M365 |
| **URL type** | `/sites/Communication-RH` | `/sites/Projet-Alpha` (ou `/teams/...`) |
| **Administration propriétaire** | Propriétaires SharePoint uniquement | Propriétaires du groupe M365 (= owners Teams) |

### 1.2 Droits sur un Site de Communication

Le site de communication n'étant pas lié à un groupe Microsoft 365, ses droits sont entièrement gérés via les groupes SharePoint natifs.

| Groupe SharePoint (défaut) | Permission | Qui ajouter |
|---|---|---|
| `[Site] Owners` | Full Control | Admins responsables — **jamais un seul propriétaire** |
| `[Site] Members` | Edit | Contributeurs (rédacteurs de contenu) |
| `[Site] Visitors` | Read | Tout le personnel pour un intranet (groupe Everyone) |

> [!WARNING]
> **Site de communication — règle des deux propriétaires minimum**
>
> Contrairement aux sites Teams, un site de communication n'a PAS de mécanisme automatique de récupération si le seul propriétaire quitte l'entreprise. Toujours avoir au moins 2 propriétaires dans le groupe `[Site] Owners`, dont un compte de service ou un compte admin.
>
> Vérification via Graph API : `GET /sites/{id}/groups/owners`

### 1.3 Droits sur un Site Teams (connecté à un groupe M365)

Pour un site connecté à un groupe Microsoft 365, la gestion des droits passe par le groupe Azure AD. Les groupes SharePoint reflètent automatiquement la composition du groupe M365.

- Membres du groupe M365 → ajoutés automatiquement au groupe SharePoint Members
- Propriétaires du groupe M365 → ajoutés automatiquement au groupe SharePoint Owners
- Toute modification directe dans SharePoint peut être réécrasée par la synchronisation M365

> [!NOTE]
> **Bonne pratique — Site Teams**
>
> Ne gérez **jamais** les droits directement dans les groupes SharePoint d'un site Teams connecté. Gérez toujours les membres et propriétaires via Azure AD (portail Entra), Teams Admin Center, ou Graph API (`/groups/{id}/members`). La synchronisation se propage automatiquement vers SharePoint (délai max. 24h, généralement quelques minutes).

---

## 2. Bibliothèques de Documents — Recherche et Droits

### 2.1 Structure d'une Bibliothèque

Une bibliothèque de documents est le conteneur principal de stockage de fichiers dans SharePoint. Chaque site contient au minimum la bibliothèque « Documents » (ou « Shared Documents »).

- Chaque bibliothèque hérite par défaut des permissions de son site parent
- Il est possible de briser cet héritage pour appliquer des droits spécifiques
- Les dossiers et fichiers peuvent également avoir des permissions distinctes (héritage brisé à chaque niveau)

### 2.2 Rechercher une Bibliothèque par Nom via Graph API

#### Lister toutes les bibliothèques d'un site

```http
# Lister les bibliothèques (drives) d'un site
GET https://graph.microsoft.com/v1.0/sites/{site-id}/drives

# Filtrer par nom (OData)
GET https://graph.microsoft.com/v1.0/sites/{site-id}/drives?$filter=name eq 'Contrats'
```

```powershell
# PowerShell équivalent
Connect-MgGraph -Scopes 'Sites.Read.All'
$siteId = (Get-MgSite -SiteId 'entreprise.sharepoint.com:/sites/MonSite').Id
Get-MgSiteDrive -SiteId $siteId | Where-Object { $_.Name -eq 'Contrats' }
```

#### Rechercher un fichier ou dossier par nom dans une bibliothèque

```http
# Rechercher dans un drive spécifique
GET https://graph.microsoft.com/v1.0/sites/{site-id}/drives/{drive-id}/root/search(q='budget2025')

# Recherche tenant-wide (tous les sites)
POST https://graph.microsoft.com/v1.0/search/query
Body :
{
  "requests": [{
    "entityTypes": ["driveItem"],
    "query": { "queryString": "budget2025 AND site:entreprise.sharepoint.com" }
  }]
}
```

### 2.3 Droits Spécifiques sur une Bibliothèque

> [!WARNING]
> **Briser l'héritage crée de la complexité**
>
> Chaque rupture d'héritage crée un « scope de permission » indépendant, invisible depuis le site parent. Multiplier les ruptures d'héritage complique les audits et l'offboarding. **Règle :** préférer des sites dédiés aux bibliothèques avec permissions brisées.

#### Lire les permissions d'une bibliothèque

```powershell
# Récupérer l'ID de la bibliothèque
$driveId = (Get-MgSiteDrive -SiteId $siteId | Where-Object { $_.Name -eq 'Contrats' }).Id

# Lister les permissions du drive (bibliothèque)
Get-MgDriveItemPermission -DriveId $driveId -DriveItemId 'root'
```

```http
# Via Graph API
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/root/permissions

# Dossier spécifique
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{folder-id}/permissions
```

#### Accorder des droits sur une bibliothèque

```http
POST https://graph.microsoft.com/v1.0/drives/{drive-id}/root/invite
Body :
{
  "recipients": [{ "email": "jean.dupont@entreprise.fr" }],
  "roles": ["read"],          // 'read', 'write', 'owner'
  "requireSignIn": true,
  "sendInvitation": false,    // false = pas d'e-mail envoyé
  "message": ""
}

# Supprimer une permission
DELETE https://graph.microsoft.com/v1.0/drives/{drive-id}/root/permissions/{permission-id}
```

---

## 3. Héritage des Droits — Gestion et Audit

### 3.1 Principe de l'Héritage

Par défaut, chaque objet SharePoint hérite des permissions de son conteneur parent. La chaîne d'héritage est la suivante :

| Niveau | Héritage par défaut |
|---|---|
| **Collection de sites** | Racine — définit les permissions de base |
| **Site (sous-site)** | Hérite de la collection de sites |
| **Bibliothèque / Liste** | Hérite du site |
| **Dossier** | Hérite de la bibliothèque |
| **Fichier / Élément** | Hérite du dossier ou de la bibliothèque |

### 3.2 Quand Briser l'Héritage — Décision

| Situation — briser l'héritage est justifié | Alternative préférable |
|---|---|
| Bibliothèque RH visible uniquement par le DRH | Créer un site SharePoint dédié RH (meilleure gouvernance) |
| Dossier confidentiel dans un site général (ex : PV de CA) | Bibliothèque dédiée avec héritage brisé au niveau bibliothèque |
| Partage ponctuel d'un fichier avec un partenaire externe | Lien de partage SharePoint avec expiration |
| Restriction temporaire d'un sous-site en cours de migration | Acceptable — documenter et rétablir l'héritage après |

### 3.3 Auditer l'Héritage via Graph API

#### Script d'audit complet — détection des héritage brisés

```powershell
Connect-MgGraph -Scopes 'Sites.Read.All','Files.Read.All'
$siteId = 'entreprise.sharepoint.com,xxxxxxxx-xxxx,yyyyyyyy-yyyy'
$drives = Get-MgSiteDrive -SiteId $siteId

foreach ($drive in $drives) {
  $perms     = Get-MgDriveItemPermission -DriveId $drive.Id -DriveItemId 'root'
  $inherited = $perms | Where-Object { $_.InheritedFrom -ne $null }
  $unique    = $perms | Where-Object { $_.InheritedFrom -eq $null }

  Write-Host "Drive : $($drive.Name)"
  Write-Host "  Héritées : $($inherited.Count)"
  Write-Host "  Uniques  : $($unique.Count)"

  if ($unique.Count -gt 0) {
    Write-Host "  --> HÉRITAGE BRISÉ sur cette bibliothèque" -ForegroundColor Yellow
  }
}
```

#### Rétablir l'héritage sur un item (PnP PowerShell)

```powershell
Connect-PnPOnline -Url 'https://entreprise.sharepoint.com/sites/MonSite' -Interactive

# Rétablir l'héritage du dossier
Set-PnPListItemPermission -List 'Contrats' `
  -Identity (Get-PnPFolder '/sites/MonSite/Contrats/DossierConfidentiel') `
  -ResetRoleInheritance

Write-Host "Héritage rétabli"
```

> [!NOTE]
> Graph API ne supporte pas encore nativement le reset d'héritage — utiliser PnP PowerShell ou SharePoint REST API pour cette opération.

---

## 4. Départ d'un Collaborateur Propriétaire de Site

### 4.1 Qu'est-ce qu'un Site Orphelin ?

Un site SharePoint est dit « orphelin » lorsqu'il n'a plus aucun propriétaire actif — c'est-à-dire quand tous les utilisateurs ayant le rôle Owner ont quitté l'organisation ou ont eu leur compte désactivé.

> [!CAUTION]
> **Risques d'un site orphelin**
>
> - Aucun responsable pour mettre à jour, corriger les droits ou supprimer les accès indésirables
> - Impossible de gérer les accès invités ou les liens de partage existants
> - Le site peut rester actif avec des données sensibles sans aucune supervision
> - Violation potentielle des politiques de sécurité et de conformité (RGPD, ISO 27001)
> - Pour un site Teams : l'équipe Teams associée peut également devenir ingérable

### 4.2 Scénario : Site Teams — Départ du Propriétaire Unique

C'est le scénario le plus fréquent et le plus risqué. Un chef de projet est le seul Owner d'une équipe Teams (= Owner du groupe M365 + Owner du site SharePoint). Il quitte l'organisation.

**Ce qui se passe automatiquement :**
- Le compte Azure AD est désactivé ou supprimé
- Si désactivé : le compte reste dans le groupe M365 mais ne peut plus se connecter
- Si supprimé : après 30 jours, le compte disparaît définitivement du groupe
- Le site SharePoint et l'équipe Teams restent actifs — **aucune suppression automatique**
- Plus aucun utilisateur ne peut gérer les membres, les droits ou les paramètres de l'équipe

#### Détection des sites orphelins

```powershell
Connect-MgGraph -Scopes 'Group.Read.All','User.Read.All'
$orphans = @()
$groups  = Get-MgGroup -Filter "groupTypes/any(c:c eq 'Unified')" -All

foreach ($g in $groups) {
  $owners = Get-MgGroupOwner -GroupId $g.Id -ErrorAction SilentlyContinue

  if ($owners.Count -eq 0) {
    $orphans += [PSCustomObject]@{
      GroupName  = $g.DisplayName
      GroupId    = $g.Id
      Status     = 'ORPHELIN'
    }
  } elseif ($owners.Count -eq 1) {
    $u = Get-MgUser -UserId $owners[0].Id -ErrorAction SilentlyContinue
    if ($u -and !$u.AccountEnabled) {
      $orphans += [PSCustomObject]@{
        GroupName  = $g.DisplayName
        GroupId    = $g.Id
        Status     = 'PROPRIÉTAIRE DÉSACTIVÉ'
      }
    }
  }
}

$orphans | Format-Table -AutoSize
$orphans | Export-Csv -Path '.\sites_orphelins.csv' -NoTypeInformation -Encoding UTF8
```

> [!TIP]
> **SharePoint Admin Center** propose un rapport natif des sites sans propriétaires : `admin.sharepoint.com > Sites actifs > Filtrer par 'Administrateurs de site' vide`. Un e-mail de rappel automatique peut être configuré pour notifier les propriétaires inactifs.

### 4.3 Procédure Complète d'Offboarding Propriétaire

> [!IMPORTANT]
> Cette procédure doit être déclenchée **AVANT** la désactivation du compte.

#### Étape 1 — Inventaire des sites et groupes possédés

```powershell
Connect-MgGraph -Scopes 'Group.Read.All','User.Read.All'
$userId = (Get-MgUser -Filter "userPrincipalName eq 'jean.dupont@entreprise.fr'").Id

$ownedGroups = Get-MgUserOwnedObject -UserId $userId | Where-Object {
  $_.AdditionalProperties['@odata.type'] -eq '#microsoft.graph.group'
}

Write-Host '--- Groupes M365 propriétés de cet utilisateur ---'
$ownedGroups | ForEach-Object {
  Write-Host "  $($_.AdditionalProperties['displayName']) — $($_.Id)"
}
```

#### Étape 2 — Transférer la propriété des groupes M365 (Sites Teams)

```powershell
$newOwnerId = (Get-MgUser -Filter "userPrincipalName eq 'marie.martin@entreprise.fr'").Id

foreach ($group in $ownedGroups) {
  $groupId = $group.Id

  # Ajouter le nouveau propriétaire
  New-MgGroupOwner -GroupId $groupId -BodyParameter @{
    '@odata.id' = "https://graph.microsoft.com/v1.0/users/$newOwnerId"
  }

  # Retirer l'ancien propriétaire
  Remove-MgGroupOwnerByRef -GroupId $groupId -DirectoryObjectId $userId
  Write-Host "[OK] $($group.AdditionalProperties['displayName']) — propriété transférée"
}
```

#### Étape 3 — Transférer la propriété des Sites de Communication (PnP PowerShell)

```powershell
Connect-PnPOnline -Url 'https://entreprise.sharepoint.com/sites/Intranet-RH' -Interactive

# Ajouter au groupe Owners
Add-PnPGroupMember -LoginName 'marie.martin@entreprise.fr' `
  -Group (Get-PnPGroup | Where-Object { $_.Title -like '*Owners*' })

# Retirer l'ancien propriétaire
Remove-PnPGroupMember -LoginName 'jean.dupont@entreprise.fr' `
  -Group (Get-PnPGroup | Where-Object { $_.Title -like '*Owners*' })
```

> Via SharePoint Admin Center : `admin.sharepoint.com > Sites actifs > [Nom du site] > Onglet 'Propriétés' > Administrateurs`

#### Étape 4 — Révoquer les sessions et désactiver le compte

```powershell
# 1. Révoquer toutes les sessions actives
Revoke-MgUserSignInSession -UserId $userId

# 2. Désactiver le compte (ne pas supprimer immédiatement)
Update-MgUser -UserId $userId -AccountEnabled:$false

# 3. Après 30 jours minimum : supprimer le compte
Remove-MgUser -UserId $userId
# Le compte passe dans la corbeille Azure AD (30 jours supplémentaires de récupération)
```

#### Étape 5 — Vérifier les droits uniques liés à l'utilisateur

```powershell
$drives = Get-MgSiteDrive -SiteId $siteId

foreach ($drive in $drives) {
  $perms = Get-MgDriveItemPermission -DriveId $drive.Id -DriveItemId 'root'
  foreach ($p in $perms) {
    if ($p.GrantedTo -and $p.GrantedTo.User.Id -eq $userId) {
      Write-Host "[ATTENTION] Permission directe trouvée dans '$($drive.Name)'"
      Write-Host "  Rôles : $($p.Roles -join ', ')"
      # Supprimer la permission résiduelle
      Remove-MgDriveItemPermission -DriveId $drive.Id -DriveItemId 'root' -PermissionId $p.Id
    }
  }
}
```

### ✅ Checklist Offboarding Propriétaire SPO

| # | Action | Statut |
|---|---|---|
| 1 | Inventaire complet des groupes M365 et sites de communication possédés | ☐ |
| 2 | Nouveau propriétaire désigné pour CHAQUE site (minimum 2 owners par site) | ☐ |
| 3 | Transfert de propriété effectué AVANT la désactivation du compte | ☐ |
| 4 | Sessions révoquées (`revokeSignInSessions`) | ☐ |
| 5 | Compte désactivé dans Azure AD | ☐ |
| 6 | Droits uniques (héritage brisé) vérifiés et nettoyés | ☐ |
| 7 | OneDrive du collaborateur transféré au manager (délai 180 jours) | ☐ |
| 8 | Compte supprimé après 30 jours de rétention | ☐ |
| 9 | Audit final : rapport `sites_orphelins.csv` régénéré | ☐ |

---

## 5. Partages Actifs — Audit et Nettoyage

### 5.1 Types de Liens de Partage SharePoint

| Type de lien | Accès accordé | Risque après départ |
|---|---|---|
| **Anyone (lien anonyme)** | Toute personne avec le lien, sans connexion | 🔴 CRITIQUE — accès public non contrôlé |
| **People in your organization** | Tout utilisateur authentifié du tenant | 🟡 Modéré — limité au tenant |
| **Specific people** | Utilisateurs/groupes nommément désignés | 🟢 Faible — ciblé, mais à vérifier |
| **Direct access** | Permission ajoutée directement à l'item | 🟡 À auditer — héritage potentiellement brisé |

### 5.2 Révoquer les Partages d'un Utilisateur via Graph API

```http
# Lister les items partagés par un utilisateur
GET https://graph.microsoft.com/v1.0/users/{userId}/drive/sharedWithMe

# Lister les permissions d'un fichier/dossier
GET https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}/permissions

# Révoquer un lien spécifique
DELETE https://graph.microsoft.com/v1.0/drives/{drive-id}/items/{item-id}/permissions/{perm-id}
```

```powershell
# PowerShell — Révoquer TOUS les liens de partage sur un item
$driveId = 'b!xxxx'
$itemId  = '01XXXXXX'
$perms   = Get-MgDriveItemPermission -DriveId $driveId -DriveItemId $itemId

foreach ($p in $perms) {
  if ($p.Link -ne $null) {  # C'est un lien de partage
    Remove-MgDriveItemPermission -DriveId $driveId -DriveItemId $itemId -PermissionId $p.Id
    Write-Host "Lien supprimé : $($p.Id)"
  }
}
```

### 5.3 Politique de Gouvernance — Recommandations Finales

| Bonne pratique | Mise en œuvre |
|---|---|
| Minimum 2 owners par site/groupe | Contrôle mensuel via script Graph API — exporter rapport CSV |
| Désactiver les liens anonymes (Anyone) | SharePoint Admin Center > Stratégies de partage > Désactiver 'Anyone' |
| Expiration des liens de partage | Forcer une durée d'expiration (ex. 30 jours) dans les paramètres tenant SPO |
| Offboarding déclenché avant désactivation | Procédure RH/IT synchronisée — transfert de propriété avant désactivation |
| Audit trimestriel des sites orphelins | Script PowerShell planifié — rapport envoyé aux admins par e-mail |
| Nommage des propriétaires dans le titre | Convention : toujours un groupe Azure AD en owner, jamais un individu seul |

---

> *Suite : Sécurisation MFA, Intune et stratégies de conformité SharePoint*

---

## 🏢 À propos

**Auteur :** Moez L'Agha — Consultant IT · SAP FI/CO  
**Structure :** MTC Computing (SIREN 820 341 558)  
**Contact :** [LinkedIn](https://www.linkedin.com/in/) · [GitHub](https://github.com/mtc-computing-com)

> Ce document fait partie de la Bibliothèque IT MTC Computing.
> Reproduction à des fins pédagogiques autorisée avec mention de la source.
