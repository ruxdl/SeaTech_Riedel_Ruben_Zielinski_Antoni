# Robot SYSMER 2A — Riedel Ruben & Zielinski Antoni

TP d'électronique embarquée du module SYSMER (SeaTech, 2e année, M. Gies) : pilotage d'un robot mobile à deux moteurs sur microcontrôleur **dsPIC33EP512MU814**.

## Ce que fait le programme

Au démarrage, `main.c` initialise l'oscillateur, les entrées/sorties, les timers 1 et 23, puis les PWM des moteurs, et fixe une consigne de vitesse de 20 % sur chaque roue. Les LED servent de témoins.

| Fichier | Rôle |
|---|---|
| `main.c` | Initialisation et boucle principale |
| `IO.c/.h` | Affectation des broches (LED, moteurs) |
| `PWM.c/.h` | Vitesse des moteurs gauche et droit, en % |
| `timer.c/.h` | Timers 1 et 23 |
| `robot.c/.h` | État du robot (consignes et commandes de vitesse) |
| `ChipConfig.c/.h` | Configuration du microcontrôleur |

Tout est dans `Embedded/Robot_Riedel_Ruben_Zielinski_Antoni.X/`.

## Compiler et flasher

Ouvrir le dossier `.X` dans **MPLAB X IDE** avec le compilateur **XC-DSC**, compiler, puis programmer la carte.
