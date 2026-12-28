# Prompt pour generer le site officiel d'OwOs

A copier-coller tel quel dans un assistant (ChatGPT, Claude, etc.).
Tous les liens d'images sont publics et verifices (HTTP 200).

---

```
Tu es le developpeur du site officiel d'OwOs, une distribution Linux basee sur
Debian 13 (Trixie) livree en ISO. Le site est publie sur GitHub Pages a partir
de la racine du depot sashou03/OwOs-client-user (branche main). Il doit
remplacer les pages actuelles (index.html, versions/0.1.1.html,
versions/0.1.0.html) par un site plus beau.

CONTRAINTES TECHNIQUES
- HTML/CSS pur : un seul fichier par page, CSS integre dans <style> dans le
  fichier, pas de framework (pas de Bootstrap, pas de Tailwind), pas de build,
  pas de dependance externe (pas de CDN, pas de police web, pas de JS
  obligatoire ; un peu de JS dedecoratif est accepte mais le site doit
  fonctionner sans JavaScript).
- Francais, langue declaree : <html lang="fr">.
- 100 % accessible WCAG AA : contrastes adequats, focus visible, texte
  alternatif sur chaque image, titres hierarchises (un seul h1 par page),
  navigation complete au clavier, zones de clic et de touche d'au moins 44x44
  px, taille de police de base 16 px, pas de texte clignotant, respect de
  prefers-reduced-motion.
- Responsive mobile d'abord, teste jusqu'a 320 px de large.
- Fichiers a produire, a la racine du depot :
  index.html (accueil), versions/0.1.1.html, versions/0.1.0.html,
  installation.html, css lie au fichier (CSS integre), et un favicon a partir
  de la marque OwOs.
- Les liens de telechargement pointent vers
  https://github.com/sashou03/OwOs-client-user/releases/latest
- Les pages Markdown (README.md, INSTALLATION.md, versions/*.md) restent la
  source de verite du contenu : ne pas inventer de fonctionnalites.

CONTENU DU SITE
1. index.html : hero avec la marque OwOs + le mot "OWOS OPEN SYSTEM",
   presentation courte (base Debian 13, installateur en mode texte, assistant
   au premier demarrage, questionnaire de 11 questions, environnement de
   bureau choisi selon le materiel et les reponses, Brave, WordCraft /
   MailCraft, commandes simplifiees uu / ii / rr / ss / nn / ncdu / info-pc),
   carte par version (0.1.1 en cours, 0.1.0), bouton telecharger l'ISO,
   tableau des commandes, lien installation, lien depot, lien signaler un
   probleme.
2. versions/0.1.1.html : nouveautes, telechargement + empreinte sha256,
   installation resumee, tableaux de score des environnements, commandes,
   changelog.
3. versions/0.1.0.html : ce que fait la 0.1.0, ses limites, pourquoi passer a
   la 0.1.1, telechargement.
4. installation.html : telechargement, verification sha256, cle USB (8 Go
   minimum, balenaEtcher / Rufus / dd), demarrage sur la cle, installateur
   (francais, AZERTY, Europe/Paris, disque guidé, mot de passe root et
   utilisateur), premier demarrage (assistant, questionnaire, installation du
   bureau), reboot, session graphique.

IMAGES (liens publics, a utiliser en src absolus)
Marque (fond transparent) :
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-mark.png
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-mark-512.png
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-mark-256.png
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-mark-64.png
Logo avec texte "OWOS OPEN SYSTEM" :
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-text.png
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-text-1024.png
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-text-512.png
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-text-64.png
Photo (cube en verre) :
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-photo.jpg
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/logo/owos-logo-photo-1024.jpg
Fonds d'ecran 16:9 (a montrer en apercu, en lien de telechargement) :
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper.png (1920x1080)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-2k.png (2560x1440)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-4k.png (3840x2160)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-preview.jpg (1280x720, apercu pour le site)
Fond d'ecran "check en verre" (bleu, bulles, coche) :
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-check-original.jpg (2688x1512, original)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-check-1920.png (1920x1080)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-check-2560.png (2560x1440)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-check-3840.png (3840x2160)
- https://raw.githubusercontent.com/sashou03/OwOs-client-user/main/branding/wallpaper/owos-wallpaper-check-preview.jpg (1280x720, apercu pour le site)

PALETTE (monochrome, pas de couleurs vives)
- texte principal #1A1A1A, fond #FFFFFF, fond secondaire / cartes #F5F5F5,
  bordures #E0E0E0, texte secondaire #6B6B6B, hover #424242, accent sombre
  #2C2C2C, lien et focus #0066CC.
- Mode sombre optionnel : fond #121212, texte #E8E8E8, surfaces #1E1E1E, via
  prefers-color-scheme, sans casser les contrastes.
- Gradient signature : linear-gradient(135deg, #1A1A1A 0%, #424242 100%) pour
  le hero et les en-tetes ; gradient clair linear-gradient(180deg, #FFFFFF 0%,
  #F5F5F5 100%) pour les cartes.
- Style : minimaliste, ecarte, inspire de macOS ; typographie systeme
  (font-family: system-ui), peu de couleurs, beaucoup d'espace, tableaux
  sobres, cartes arrondies, ombres tres discretes.

LIVRABLE
Renvoie le code complet de chaque fichier, un par un, pret a coller dans le
depot, sans explication. Ne modifie aucun autre fichier.
```

---

## Notes d'usage

- Depot : https://github.com/sashou03/OwOs-client-user
- Site (apres activation de GitHub Pages : branche `main`, dossier `/`) :
  https://sashou03.github.io/OwOs-client-user/
- Si les pages sont servies depuis la racine du depot, le dossier
  `branding/` est accessible par les chemins relatifs
  (`branding/logo/...`) : dans ce cas remplace les liens bruts ci-dessus par
  ces chemins relatifs.
