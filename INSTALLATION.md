# Installer OwOs

Guide d'installation pour l'utilisateur. L'installation se fait à partir de l'ISO téléchargée sur la page des releases : https://github.com/sashou03/OwOs-client-user/releases/latest

## 1. Télécharger et vérifier l'ISO

- Télécharger `OwOs-<version>.iso` (par exemple `OwOs-0.1.1.iso`)
- Télécharger l'empreinte `OwOs-<version>.iso.sha256` publiée sur la même release
- Vérifier avant d'installer :
  ```bash
  sha256sum OwOs-0.1.1.iso
  # la ligne doit correspondre à l'empreinte publiée
  ```

## 2. Préparer la clé USB

- Clé USB d'au moins 8 Go
- Écrire l'ISO sur la clé avec balenaEtcher, Rufus, ou :
  ```bash
  sudo dd if=OwOs-0.1.1.iso of=/dev/sdX bs=4M status=progress
  sync
  ```
  (remplacer `sdX` par la clé, vérifier avec `lsblk` ; **toutes les données de la clé sont effacées**)

## 3. Installer sur le disque

1. Démarrer la machine sur la clé USB (BIOS/UEFI : menu de boot, choisir la clé).
2. L'installateur se lance en français : clavier AZERTY, fuseau Europe/Paris, partitionnement guidé sur le disque entier. **Aucun choix d'environnement n'est demandé pendant l'installation.**
3. Répondre aux deux écrans restants : mot de passe root et création du premier utilisateur.
4. L'installation se termine, redémarrer sur le disque.

## 4. Premier démarrage : assistant OwOs

Au premier démarrage, il n'y a pas de bureau. Se connecter en `root` sur la console :

1. Diagnostic matériel (`info-pc`) : CPU, RAM, GPU, disques
2. **Questionnaire de 11 questions** : usage, familiarité (macOS, Windows, terminal), accessibilité, type de disque, système utilisé aujourd'hui (Windows, Mac, Linux, Téléphone, Aucun)
3. Le moteur de score choisit l'environnement (GNOME, XFCE, LXQt ou MATE) adapté au matériel et aux réponses
4. L'assistant télécharge et installe le bureau choisi, le navigateur **Brave**, le profil de logiciels et les applications Craft ; **KDE Connect** est installé si l'utilisateur vient du Téléphone
5. Redémarrer : `sudo reboot` — la session graphique s'ouvre sur le bureau choisi, avec le fond d'écran OwOs

## 5. Vérifications après l'installation

```bash
cat /etc/debian_version           # trixie (Debian 13)
cat /etc/os-release               # VERSION_ID = numéro de version d'OwOs
groups                            # doit contenir maintenance et helpdesk
sudo uu -s                        # simulation de mise à jour, rien n'est installé
xdg-settings get default-web-browser   # brave-browser.desktop
sudo owos-apps --list             # applications Craft disponibles
cat /var/log/owos.log             # journal des commandes
```

## 6. En cas de problème

- Relancer l'assistant : `sudo rm /etc/owos/configured && sudo owos-first-run`
- Questionnaire seul : `sudo owos-questionnaire --gui`
- Journal des commandes : `/var/log/owos.log`
- Manuel utilisateur : [MANUEL-UTILISATEUR.md](MANUEL-UTILISATEUR.md), aussi dans le système (`/usr/share/doc/owos/`)
- Signaler un problème : https://github.com/sashou03/OwOs-client-user/issues
