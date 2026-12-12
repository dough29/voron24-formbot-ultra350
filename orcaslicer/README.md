# Profils OrcaSlicer (2.5.x)

Profils **autonomes** (sans héritage) pour la Voron 2.4 R2 Ultra 350 :

| Dossier | Fichier | Contenu |
|---|---|---|
| `machine/` | `Voron 2.4 350 Ultra.json` | zone 350x350x340, Klipper, `PRINT_START` / `PRINT_END`, étiquetage des objets (`exclude_object`) |
| `process/` | `Voron 0.20mm.json` | 0,20 mm, 3 parois, gyroid 15 %, accélérations 3000 mm/s² (comme `max_accel`), mesh adaptatif via objets étiquetés |
| `filament/` | `Voron PLA / PETG / ABS.json` | températures, plateau (60 / 80 / 100 °C), ventilateur, pression advance de départ |

## Installation

Copiez les dossiers `machine`, `process` et `filament` dans
`%APPDATA%\OrcaSlicer\user\default\` (Windows), puis relancez OrcaSlicer.

## À savoir

- Le gcode de début chauffe le plateau (`M190`), appelle `PRINT_START` (homing, QGL, mesh adaptatif), chauffe la buse (`M109`), puis trace une ligne d'amorçage.
- `PRINT_START` ne chauffe rien : c'est le slicer qui le fait avant.
- Le **pressure advance** (0,04 à 0,05) est une valeur de départ : refaites le calibrage pour votre filament.
- Les accélérations restent à 3000 mm/s² pour les premières impressions ; l'input shaper autorise plus (voir le README principal).
- Pas d'adresse d'hôte Moonraker dans les profils : à ajouter dans Orca (Périphérique → hôte d'impression).
