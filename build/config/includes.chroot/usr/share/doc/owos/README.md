# OwOs

**OwOs** est une distribution Linux basée sur **Debian 13 (Trixie)** qui s'installe avec une ISO et un assistant guidé. Elle détecte le matériel de la machine, pose 11 questions sur l'usage, puis installe l'environnement de bureau adapté, le navigateur et les applications utiles.

- **Version actuelle : 0.1.1** — page de la version : https://sashou03.github.io/OwOs-client-user/versions/0.1.1.html
- **Version précédente : 0.1.0** — page : https://sashou03.github.io/OwOs-client-user/versions/0.1.0.html
- **Télécharger l'ISO** : https://github.com/sashou03/OwOs-client-user/releases/latest
- **Historique des versions** : [CHANGELOG.md](CHANGELOG.md) — nouveautés détaillées dans `versions/`

## Ce que fait OwOs

1. **L'ISO démarre sur l'installateur** : français, clavier AZERTY, fuseau Europe/Paris, partitionnement guidé du disque. Seuls le mot de passe root et la création du premier utilisateur sont demandés.
2. **Assistant au premier démarrage** : diagnostic matériel (`info-pc`), puis un **questionnaire de 11 questions** sur l'usage (bureautique, web, développement, jeu, multimédia, administration), la familiarité (macOS, Windows, terminal), l'accessibilité, le type de disque et le système utilisé aujourd'hui (Windows, Mac, Linux, Téléphone, Aucun).
3. **Choix de l'environnement** : un moteur de score classe GNOME, XFCE, LXQt et MATE selon le matériel et les réponses. L'environnement choisi est téléchargé et installé avec les logiciels du profil.
4. **Session prête à utiliser** : connexion sur le bureau choisi, navigateur **Brave** par défaut, fond d'écran OwOs, commandes simplifiées.

**Application essentielle** : Brave (navigateur), WordCraft (écriture de documents) et MailCraft (mails) sous licence Craft, installés en Flatpak. Firefox et LibreOffice ne sont pas installés.

## Installer

1. Télécharger l'ISO `OwOs-<version>.iso` depuis la page des releases et vérifier l'empreinte :
   ```bash
   sha256sum OwOs-0.1.1.iso   # comparer avec l'empreinte publiée sur la release
   ```
2. Écrire l'ISO sur une clé USB d'au moins 8 Go (balenaEtcher, Rufus, ou `dd`) et démarrer la machine sur la clé.
3. Suivre l'installateur (français, AZERTY, Europe/Paris, disque guidé), créer l'utilisateur.
4. Au premier démarrage, se connecter en `root` sur la console : l'assistant se lance (diagnostic, questionnaire, installation du bureau). Puis `sudo reboot` pour la session graphique.

Machine conseillée : 2 cœurs, 4 Go de RAM, 20 Go de disque. Une connexion Internet est nécessaire pour l'installation de l'environnement choisi.

## Commandes simplifiées

| Tapez | Ce que ça fait |
|---|---|
| `uu` | Mettre à jour la liste des paquets et installer les mises à jour |
| `uu -s` | Simuler la mise à jour (rien n'est installé) |
| `ii <logiciel>` | Installer des logiciels |
| `rr <logiciel>` | Supprimer des logiciels |
| `ss <mot>` | Chercher des logiciels |
| `nn` | Nettoyage (paquets inutiles + cache) |
| `ncdu` | Analyser l'espace disque |
| `info-pc` | Diagnostic matériel (ajouter `--json`) |

Opérations qui modifient le système : `sudo uu -y`, `sudo ii <logiciel>`, `sudo rr <logiciel>`, `sudo nn`. Journal des opérations : `/var/log/owos.log`.

## Droits et sécurité

- Le compte root est verrouillé : tout passe par `sudo`.
- Les groupes `maintenance` et `helpdesk` ont des droits limités à des commandes précises, sans mot de passe : `uu`, `ii`, `rr`, `nn`, `owos-apply` pour la maintenance ; `info-pc`, `owos-questionnaire`, `owos-first-run` pour l'assistance.
- Les commandes `sudo` sont journalisées.

## Applications Craft et KDE Connect

```bash
sudo owos-apps --list   # applications disponibles
sudo owos-apps          # installe WordCraft, MailCraft et le launcher
```

KDE Connect est installé automatiquement si l'utilisateur vient du Téléphone (11ᵉ question du questionnaire).

## Relancer l'assistant

```bash
sudo rm /etc/owos/configured
sudo owos-first-run
```

Questionnaire seul : `sudo owos-questionnaire --gui`. Application d'un choix : `sudo owos-apply --env gnome --profile bureautique`.

## Manuel et documentation

- [MANUEL-UTILISATEUR.md](MANUEL-UTILISATEUR.md) — manuel complet de l'utilisateur
- [INSTALLATION.md](INSTALLATION.md) — guide d'installation
- [versions/0.1.1.md](versions/0.1.1.md) — nouveautés de la 0.1.1
- [versions/0.1.0.md](versions/0.1.0.md) — nouveautés de la 0.1.0
- Site des versions : https://sashou03.github.io/OwOs-client-user/
- Projet général : https://github.com/sashou03/OwOs
- Signaler un problème : https://github.com/sashou03/OwOs-client-user/issues
