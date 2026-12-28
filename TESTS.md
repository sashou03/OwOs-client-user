# Rapports de tests OwOs

Checklist de vérification de l'ISO sur une machine (VM ou physique). Les résultats sont repris dans la page de chaque version (`versions/`).

## 1. Installation

- ☑️ L'ISO démarre (UEFI et Legacy) sur l'installateur en mode texte
- ☑️ Installateur en français, clavier AZERTY, fuseau Europe/Paris, partitionnement guidé disque entier
- ☑️ **Aucun choix d'environnement demandé pendant l'installation**
- ☑️ Écrans restants : mot de passe root, création du premier utilisateur
- ☑️ Premier démarrage sans bureau : login `root` → l'assistant se lance sur la console
- ☑️ Assistant relançable : `sudo rm /etc/owos/configured && sudo owos-first-run` ; il ne se relance pas au 2ᵉ démarrage

## 2. Assistant et questionnaire

- ☑️ `info-pc` affiche CPU, RAM, GPU, disques corrects ; `info-pc --json` est un JSON valide
- ☑️ Les **11 questions** s'affichent, réponses enregistrées dans `/etc/owos/answers.conf`
- ☑️ Recommandation écrite dans `/var/lib/owos/recommendation.json` ; un environnement sous le seuil de RAM est exclu
- ☑️ Q11 `systeme=telephone` : bureau favorisé avec intégration mobile et `kdeconnect` installé
- ☑️ Bureau choisi installé (tâche `task-*-desktop`), puis session graphique au redémarrage (`systemctl get-default` → `graphical.target`)

## 3. Système après installation

- ☑️ `cat /etc/debian_version` → trixie (Debian 13) pour la 0.1.1
- ☑️ `cat /etc/os-release` → `VERSION_ID` = numéro de la version
- ☑️ `groups` contient `maintenance` et `helpdesk` ; `su - root` échoue (root verrouillé)
- ☑️ `sudo visudo -cf /etc/sudoers.d/owos` passe ; un utilisateur hors des groupes doit donner le mot de passe
- ☑️ `ncdu` mesure l'occupation disque
- ☑️ `sudo uu -s` simule sans rien installer ; `sudo ii <logiciel>`, `sudo rr <logiciel>`, `ss <mot>`, `sudo nn` fonctionnent
- ☑️ Journal `/var/log/owos.log` contient les lignes `[uu]`, `[ii]`, `[rr]`, `[nn]`, `[owos-apps]`
- ☑️ Brave : installé, navigateur par défaut (`xdg-settings get default-web-browser` → `brave-browser.desktop`), Firefox absent
- ☑️ LibreOffice absent ; WordCraft et MailCraft dans le menu après `sudo owos-apps`
- ☑️ Remote Flatpak ArtCraft visible (`flatpak remotes`), `sudo owos-apps --list` affiche les applications Craft
- ☑️ Fond d'écran OwOs appliqué au bureau

## 4. Résultats connus

| Date | Version | Machine | Résultat |
|---|---|---|---|
| 2026-12-28 | 0.1.1 (scripts + score) | test local Git Bash | Cas petit PC : LXQt recommandé, 3 environnements exclus. Cas 8 cœurs / 8 GiB SSD : GNOME. 11 réponses enregistrées, bonus Téléphone sur GNOME |
| 2026-12-27 | 0.1.0 ISO 1,9 Go | VM Debian | ISO produite et testée : Debian 12 démarre, session live avec GNOME ; « Installer sur le disque » n'ouvre pas de fenêtre |
| à compléter | 0.1.1 ISO | VM | ⏳ à faire |
