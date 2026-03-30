# 🔐 Connexion_AD

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=for-the-badge)
![Windows](https://img.shields.io/badge/Windows-Server-0078D6?style=for-the-badge)
![Licence](https://img.shields.io/badge/Licence-MIT-green?style=for-the-badge)

Scripts PowerShell permettant de lister les connexions réussies sur les serveurs membres d'un domaine Active Directory. Utile pour l'audit de sécurité, la détection d'accès anormaux et la supervision des comptes.

---

## Fonctionnalités

- Liste toutes les connexions réussies (Event ID 4624) sur les serveurs AD
- Filtre par utilisateur, machine ou plage horaire
- Export des résultats en CSV ou affichage console
- Version refactorisée avec meilleure lisibilité et performances

---

## Prérequis

- PowerShell 5.1 ou supérieur
- Droits d'administration sur les serveurs cibles
- Module ActiveDirectory (`RSAT`) installé
- Accès aux journaux d'événements Windows des serveurs

---

## Installation

```powershell
git clone https://github.com/Axolotty/Connexion_AD.git
cd Connexion_AD
```

Débloquer les scripts si nécessaire :

```powershell
Unblock-File .\Liste_Default.ps1
```

---

## Utilisation

### Script par défaut

```powershell
.\Liste_Default.ps1
```

Affiche les connexions réussies sur tous les serveurs du domaine avec les informations : nom d'utilisateur, machine source, horodatage.

### Version refactorisée

Le dossier `Liste_Refactor` contient une version améliorée avec :
- Meilleure gestion des erreurs
- Filtres paramétrables
- Sortie structurée

```powershell
.\Liste_Refactor\liste.ps1 -Server "SRV-DC01" -User "jdupont"
```

---

## Paramètres disponibles

| Paramètre | Description | Exemple |
|-----------|-------------|---------|
| `-Server` | Serveur cible (défaut : tous les serveurs AD) | `"SRV-DC01"` |
| `-User` | Filtrer par nom d'utilisateur | `"jdupont"` |
| `-StartDate` | Date de début | `"2024-01-01"` |
| `-EndDate` | Date de fin | `"2024-01-31"` |
| `-Export` | Exporter en CSV | `"C:\logs\connexions.csv"` |

---

## Exemple de sortie

```
Utilisateur      Machine Source    Date/Heure
-----------      --------------    ----------
jdupont          PC-BUREAU-01      2024-01-15 08:32:11
mmartin          LAPTOP-COMPTA     2024-01-15 09:14:05
```

---

## Structure du projet

| Fichier / Dossier | Description |
|-------------------|-------------|
| `Liste_Default.ps1` | Script de base, liste simple des connexions |
| `Liste_Refactor/` | Version améliorée avec paramètres et filtres |

---

## Licence

MIT © Axolotty
