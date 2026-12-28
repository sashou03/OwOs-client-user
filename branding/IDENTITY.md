# Identité système OwOs

Ce document décrit comment l'identité système d'OwOs a été configurée pour le rendre unique.

## Modifications apportées

### 1. /etc/os-release

Fichier personnalisé remplaçant toutes les références Debian :
- `PRETTY_NAME="OwOs"`
- `NAME="OwOs"`
- `ID=owos`
- `VERSION="0.1.1 (OwOs)"`
- `VERSION_ID="0.1.1"`
- Liens vers le dépôt GitHub

### 2. MOTD (Message of the Day)

Message d'accueil avec logo ASCII OwOs.

### 3. Hostname

Nom d'hôte par défaut : `owos`

### 4. Neofetch

Configuration personnalisée affichant "OwOs" avec palette monochrome (noir/blanc/gris).

### 5. GDM (Ecran de connexion)

Thème CSS personnalisé avec couleurs monochrome pour l'écran de connexion GNOME.

## Emplacements dans le système installé

- `/etc/os-release` (nom et numéro de version d'OwOs)
- `/etc/motd` (message de bienvenue sur la console)
- `/etc/hostname` (`owos`)
- `/etc/skel/.config/neofetch/config.conf` (affichage du logo dans `neofetch`)
- `/usr/share/gnome-shell/theme/owos-gdm.css` (écran de connexion)

Les fichiers de construction correspondants se trouvent dans le dépôt privé de construction.
