# Profils OrcaSlicer (2.5.x)

Profils **autonomes** (sans héritage) pour la Voron 2.4 R2 Ultra 350 :

| Dossier | Fichier | Contenu |
|---|---|---|
| `machine/` | `Voron 2.4 350 Ultra.json` | zone 350x350x340, Klipper, `PRINT_START` / `PRINT_END`, étiquetage des objets (`exclude_object`) |
| `process/` | `Voron 0.20mm.json` | 0,20 mm, 3 parois, gyroid 15 %, accélérations 1500 à 4500 mm/s² selon le type de ligne, mesh adaptatif via objets étiquetés |
| `filament/` | `Voron PLA / PETG / ABS.json` | températures, plateau (60 / 80 / 100 °C), ventilateur, pression advance ; PETG calibré, PLA et ABS à calibrer |

## Installation

Copiez les dossiers `machine`, `process` et `filament` dans
`%APPDATA%\OrcaSlicer\user\default\` (Windows), puis relancez OrcaSlicer.

## À savoir

- Le gcode de début chauffe le plateau (`M190`), appelle `PRINT_START` (homing, QGL, mesh adaptatif), chauffe la buse (`M109`), puis trace une ligne d'amorçage.
- `PRINT_START` ne chauffe rien : c'est le slicer qui le fait avant.
- **PETG** : calibré (voir le README principal). Le **PLA** et l'**ABS** ont des valeurs de départ : calibrez-les.
- **À tester** : accélérations jusqu'à 4500 mm/s² et débit PETG à 14 mm³/s. Valeurs sûres : 1000 à 3000 mm/s² et 12 mm³/s.
- Orca plafonne toutes les accélérations aux limites du profil **machine** (`machine_max_acceleration_*`) : sans ces clés, le g-code restait à 1000 mm/s².
- `max_accel` vaut 3000 dans `printer.cfg`, mais le g-code d'Orca le remplace par `SET_VELOCITY_LIMIT`.
- À vérifier : le g-code du cube test ne contenait pas d'objets étiquetés, le mesh adaptatif couvrait alors tout le plateau.
- Pas d'adresse d'hôte Moonraker dans les profils : à ajouter dans Orca (Périphérique → hôte d'impression).
