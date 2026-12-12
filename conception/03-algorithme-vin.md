# Algorithme 1 : lecture du VIN en interrogeant chaque calculateur (brouillon)

## Étape 1 : détection du protocole (câble J2534)
Essais dans l'ordre, arrêt au premier qui répond :
1. CAN ISO 15765, 500 kbit/s, identifiants 11 bits
2. CAN 500 kbit/s 29 bits, puis CAN 250 kbit/s (11 et 29 bits)
3. K-Line ISO 14230 (KWP2000), init rapide
4. K-Line ISO 9141, init 5 bauds
5. J1850 (PWM puis VPW)
Résultat : protocole + débit, gardés pour la suite.

## Étape 2 : demande OBD à tous (mode 09, PID 02)
- Requête fonctionnelle (CAN 11 bits : 0x7DF ; 29 bits : 0x18DB33F1).
- Écoute de toutes les réponses pendant un délai court (ex. 200 ms), réponses en plusieurs trames (ISO-TP).
- Chaque calculateur qui répond est noté avec son adresse (0x7E8 à 0x7EF).

## Étape 3 : demande à chaque calculateur un par un
- UDS : service 0x22, identifiant 0xF190 (VIN), en adressage physique.
- Si refus : ouverture de session étendue (0x10 0x03) puis nouvel essai.
- KWP2000 : service 0x1A, identifiant 0x90.
- Calculateurs visés : ceux trouvés à l'étape 2, puis plage d'adresses connue du constructeur.

## Étape 4 : contrôle de chaque VIN reçu
- 17 caractères, sans I, O ni Q.
- Chiffre de contrôle (position 9) : bloquant pour l'Amérique du Nord, simple avertissement ailleurs.

## Étape 5 : comparaison
- VIN retenu : celui donné par la majorité des calculateurs (priorité au calculateur moteur).
- Si un calculateur donne un autre VIN : alerte « calculateur d'un autre véhicule » (pièce d'occasion ou échangée).

## Étape 6 : si aucun VIN
Saisie manuelle par le mécanicien, avec le même contrôle.

## Résultat
VIN, liste des calculateurs qui l'ont donné, état de cohérence, décodage de base (constructeur par les 3 premiers caractères, année par le 10e).
