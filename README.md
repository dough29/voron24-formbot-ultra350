# voron24-formbot-ultra350

Configuration Klipper d'une **Voron 2.4 R2 Ultra 350 mm** (kit Formbot), suivie au fil de la mise en service.
Le dépôt sert de journal des évolutions : un commit par changement significatif.

> Projet personnel, fourni tel quel. Vérifiez chaque broche et chaque valeur avant de l'utiliser sur votre machine :
> la config Formbot officielle contient des erreurs (voir `docs/pins.md`).

## Matériel

| Élément | Modèle |
|---|---|
| Carte principale | BTT Manta M8P V2.0 (STM32H723) + CB1, en pont USB-CAN |
| Tête | SB2209 CAN (RP2040), Dragon (Phaetus), cartouche 24 V 70 W, PT1000 |
| Sonde | Cartographer 3D (CAN, V2/V3, stm32f042) avec le plugin `cartographer3d-plugin` |
| Drivers | 6 x TMC2209 (UART) : X, Y et 4 Z |
| Alimentation | Mean Well LRS-200-24, SSR Omron G3NB-210B-1, plateau silicone secteur |
| Filtre / extraction | Nevermore, extraction arrière, 2 ventilateurs d'électronique |
| LED | Stealthburner (3 LED), 2 bandeaux châssis (36 LED) |

Logiciel : Klipper 0.14 (hôte ; firmwares des 3 MCU restés en 0.13), Moonraker 0.11.0, Mainsail, image BTT CB1 (Debian).

## État

- [x] Moteurs, drivers, homing X/Y/Z, QGL
- [x] Cartographer (scan), mesh 20x20 à chaud (100 °C), mesh adaptatif dans `PRINT_START`
- [x] Plateau chauffant + PID, PID de la buse
- [x] Ventilateurs, Nevermore, exhaust, LED d'état
- [x] Input shaper (MZV, X 54,2 Hz, Y 40,4 Hz)
- [x] Profils OrcaSlicer (`orcaslicer/`)
- [x] Calibration PETG et cube de calibration (29,95 x 29,97 x 30,00 mm)
- [x] Parking de fin d'impression (Z+20, X175 Y350)
- [ ] Accélérations 4500 mm/s² et débit 14 mm³/s (à tester)
- [ ] Nettoyage de buse (brosse), Cartographer en mode touch

## Calibration PETG (eSUN noir, séché)

| Réglage | Valeur |
|---|---|
| Buse / plateau | 240 °C / 80 °C |
| Ratio de débit | 0,857 |
| Pressure advance | 0,072 |
| Rétraction | 1 mm à 40 mm/s, z_hop 0,2 |
| Décalage Z 1re couche (`ZOFF`) | +0,25 |

Un PETG humide donne des fils quelle que soit la rétraction : séchez la bobine avant de calibrer.
Ces valeurs dépendent de la machine et de la bobine.

## Utiliser cette config

1. `printer.cfg` contient `REPLACE_WITH_YOUR_UUID` : remplacez les trois `canbus_uuid` par ceux de vos cartes
   (`~/klippy-env/bin/python ~/klipper/scripts/canbus_query.py can0`).
2. Adaptez `[cartographer]` (`x_offset` / `y_offset`) et recalibrez le modèle de scan.
3. Le bloc `#*# <---- SAVE_CONFIG ---->` en bas contient **mes** valeurs (PID, modèle du Cartographer, mesh) : ne le reprenez pas.
4. Refaites `PID_CALIBRATE` (buse et plateau).

Voir aussi `docs/pins.md` et `docs/pieges.md`.
