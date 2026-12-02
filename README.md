# Robot SYSMER 2A — Riedel Ruben & Zielinski Antoni

Projet d'électronique embarquée du module SYSMER (2e année, SeaTech, encadré par M. Gies) : programmation du robot mobile sur microcontrôleur **dsPIC33EP512MU814**.

## Contenu

Le projet MPLAB X se trouve dans `Embedded/Robot_Riedel_Ruben_Zielinski_Antoni.X/` :

| Fichier | Rôle |
|---|---|
| `main.c` | Point d'entrée : initialisation de l'oscillateur, des E/S, des timers et des PWM |
| `ChipConfig.c/.h` | Configuration du microcontrôleur et de l'oscillateur |
| `IO.c/.h` | Affectation des broches (LED, moteurs) |
| `timer.c/.h` | Timers 1 et 23 |
| `PWM.c/.h` | Commande en vitesse des moteurs gauche et droit |
| `robot.c/.h` | État du robot (consignes et commandes de vitesse) |
| `Toolbox.c/.h` | Fonctions utilitaires |

## Compiler

Ouvrir le dossier `.X` dans **MPLAB X IDE** avec le compilateur **XC-DSC**, puis compiler et flasher la carte.
