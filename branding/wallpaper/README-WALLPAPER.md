# Fond d'écran OwOs

Le fond d'écran est l'image du cube en verre OwOs sur fond noir. L'image est installée dans le système :

```
/usr/local/share/backgrounds/owos-wallpaper.png
```

Les fichiers sont dans `branding/wallpaper/` (versions pour le site) et dans le dépôt privé de construction (versions pour l'ISO).

## Fichiers disponibles

| Usage | Taille | Fichier |
|---|---|---|
| Standard (Full HD, la plupart des écrans) | **1920 x 1080** | `owos-wallpaper.png` |
| Écran 2K / QHD | **2560 x 1440** | `owos-wallpaper-2k.png` |
| Écran 4K | **3840 x 2160** | `owos-wallpaper-4k.png` |
| Aperçu pour le site | **1280 x 720** | `owos-wallpaper-preview.jpg` |

Le logo est dans `branding/logo/` : `owos-logo-mark.png` (marque seule, fond transparent), `owos-logo-text.png` (marque + OWOS OPEN SYSTEM), `owos-logo-photo.jpg` (cube en verre), et les redimensionnements `owos-logo-mark-512/256/64.png`, `owos-logo-text-1024/512/64.png`, `owos-logo-photo-1024.jpg`.

Recommandations :
- Format **PNG**, compressé (moins de 1 Mo pour 1920x1080).
- Fond sombre en bas, logo OwOs centré sur la zone haute : les icônes du dock
  et les noms d'icônes se lisent mieux sur un fond dégradé.
- Variante sombre utile pour GNOME (mode sombre) : mêmes tailles, logo en clair.
- Ne pas mettre de texte dans la partie basse de l'image (dock en bas).

## Ce qui installe le fond d'écran

- `usr/local/bin/owos-wallpaper` : applique l'image au lanceur de session
  (GNOME via gsettings, XFCE via xfconf, LXQt via pcmanfm-qt).
- `etc/xdg/autostart/owos-wallpaper.desktop` : exécuté à chaque login.
- `etc/skel/.config/owos-setup.sh` : fond d'écran GNOME au premier login.

Si l'image est absente, les environnements gardent leur fond par défaut.
