# Pièges rencontrés

- **Cartographer qui échoue au reset** après un `RESTART` : faire un `FIRMWARE_RESTART`. Si ça persiste, couper complètement l'alimentation 24 V quelques secondes.
- **Chaque redémarrage de Klipper** fait perdre le homing et la QGL.
- **Plateau chauffant** : le test de chauffe a déclenché `not heating at expected rate` tant que le SSR n'était pas sur la bonne sortie (PA1, pas PF5).
- **Film protecteur du PEI** : à retirer avant de chauffer.
- **SB2209** : DIP pour PT1000 2 fils = 1 ON, 2 ON, 3 OFF, 4 ON.
- **Cartographer** : brosse en laiton déconseillée (court-circuit possible), utiliser le racloir silicone.
- **SAVE_CONFIG** : la section `control: watermark` du plateau est remplacée par le PID sauvegardé en bas du fichier.
- **Mesh adaptatif** : demande `[exclude_object]` et l'option « Étiqueter les objets » dans le slicer.
