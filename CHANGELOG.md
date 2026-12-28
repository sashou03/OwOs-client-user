# Historique des versions OwOs Client

Chaque version a sa page web (`versions/0.1.1.html`, publié sur GitHub Pages), son readme de nouveautés (`versions/0.1.1.md`) et sa release GitHub avec l'ISO.

## 0.1.1 — 2026-12-28

Version client. Page web : https://sashou03.github.io/OwOs-client-user/versions/0.1.1.html — readme des nouveautés : [versions/0.1.1.md](versions/0.1.1.md) — release : `v0.1.1` (ISO `OwOs-0.1.1.iso`).

**Ajouts**
- Base Debian 13 (trixie)
- Setup en debian-installer mode texte : l'ISO démarre directement sur l'installateur, préseed prérempli (français, AZERTY, Europe/Paris, disque guidé)
- Questionnaire 11 questions : « Quel système utilises-tu aujourd'hui ? » (Windows, Mac, Linux, Téléphone, Aucun)
- Poids `systeme_*` dans le moteur de score : venir du Téléphone favorise GNOME
- KDE Connect installé quand l'utilisateur vient du Téléphone
- `owos-brave` : dépôt Brave + navigateur par défaut sur le système installé
- `owos-wallpaper` + autostart : fond d'écran OwOs appliqué (GNOME gsettings, XFCE xfconf, LXQt pcmanfm-qt)
- Page web par version (racine du dépôt : `index.html`, `versions/0.1.1.html`)

**changements**
- Le bureau n'est plus embarqué dans l'ISO : il est téléchargé et installé après le questionnaire (`task-*-desktop`), ISO allégée (plus de gnome-core ni apps GNOME)
- Liste des paquets de l'ISO allégée ; `systemctl set-default graphical.target` posé après l'installation du bureau
- Assistant lancé par `/etc/profile.d/owos-first-run.sh` (console, login root) ; marqueur `/etc/owos/configured`

**Corrections**
- Le problème « Installer sur le disque : la fenêtre ne s'ouvre pas » est contourné : le setup est l'installateur texte au démarrage de l'ISO
- Hooks en `.hook.chroot` (les anciens `.chroot` étaient ignorés par live-build v3)
- `gpgv`, `apt-utils`, `ca-certificates` inclus dans la base du chroot (`--debootstrap-options`)
- Journal sudo par commande (`Defaults!/usr/local/bin/uu ...`) au lieu d'une exigence de pty globale (qui cassait sudo lancé depuis une interface graphique)

## 0.1.0 — 2026-12-27

Version de base. Readme des nouveautés : [versions/0.1.0.md](versions/0.1.0.md) — release `v0.1.0` dans le dépôt [sashou03/OwOs](https://github.com/sashou03/OwOs) (ISO `OwOs-0.1.0.iso`).

- Session live Debian 12 + GNOME, questionnaire 10 questions (Zenity/whiptail), moteur de score
- Commandes simplifiées `uu`, `ii`, `rr`, `ss`, `nn` + sudoers par groupes `maintenance` / `helpdesk`, root verrouillé
- Craft apps WordCraft et MailCraft via Flatpak (remote ArtCraft), Brave ajouté au build
- Version visible : `cat /etc/os-release` → `VERSION_ID="0.1.0"` ; ISO `OwOs-0.1.0.iso`
