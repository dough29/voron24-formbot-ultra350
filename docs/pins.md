# Broches de la Manta M8P V2.0 (validées sur la machine)

La config Formbot (guide du Pro+) mélange plusieurs noms. Valeurs vérifiées une par une :

| Fonction | Broche | Remarque |
|---|---|---|
| Ventilateur FAN0 | PF7 | Nevermore |
| Ventilateur FAN1 | PF6 | ventilateur d'électronique |
| Ventilateur FAN2 | PF9 | ventilateur d'électronique |
| Ventilateur FAN3 | PF8 | extraction arrière |
| Plateau chauffant (SSR) | PA1 | sortie HE1 (VBB), pas la sortie HB (PF5) |
| Capteur plateau | PB1 | TB |
| Bandeaux LED châssis | PD15 | port « RGB Strips », GRB |
| Neopixel tête | EBBCan:gpio16 | GRBW, 3 LED |

- Les cavaliers VF0 à VF3 choisissent la tension des ventilateurs : posez le cavalier VIN (24 V), sans lui rien ne tourne.
- Les noms de moteurs Formbot (Motor5/6/7) sont faux : les broches de la config correspondent aux Motor3A, 4, 5, 6 officiels de BTT.
- Plateau fixe, portique mobile en Z : `+Z` = le portique monte. Les `dir_pin` d'origine sont corrects.

## Moteurs Z

| Section | Connecteur | Position |
|---|---|---|
| `stepper_z` | Motor3A | avant gauche |
| `stepper_z1` | Motor4 | arrière gauche |
| `stepper_z2` | Motor5 | arrière droit |
| `stepper_z3` | Motor6 | avant droit |

Test pour vérifier : `FORCE_MOVE STEPPER=stepper_z DISTANCE=3 VELOCITY=3 ACCEL=50`, un moteur à la fois, en regardant quel coin bouge.
