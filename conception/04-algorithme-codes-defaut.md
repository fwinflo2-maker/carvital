# Algorithme 2 : lecture des codes défaut (brouillon)

Pré-requis : protocole et liste des calculateurs trouvés par l'algorithme du VIN.

## Étape 1 : état général (OBD standard)
- Mode 01 PID 01 : voyant moteur allumé ou non, nombre de codes.

## Étape 2 : codes OBD standard (demande à tous)
- Mode 03 : codes confirmés.
- Mode 07 : codes en attente.
- Mode 0A : codes permanents.
- Mode 02 : données figées (freeze frame) du premier code.

## Étape 3 : codes de chaque calculateur (un par un)
- UDS : service 0x19, sous-fonction 0x01 (nombre) puis 0x02 avec masque 0xFF (code + état).
- Données figées : 0x19 0x04 ; données étendues : 0x19 0x06.
- KWP2000 : service 0x18.
- Calculateur qui ne répond pas ou refuse : noté « non lu », la lecture continue avec les autres.

## Étape 4 : décodage
- OBD : 2 octets → lettre P, C, B ou U + 4 chiffres (ex. P0301).
- UDS : 3 octets + octet d'état (confirmé, en attente, test échoué, voyant demandé).

## Étape 5 : description
- Base locale SQLite : codes génériques (P0xxx, etc.), puis codes constructeur par marque.
- Code inconnu : affiché tel quel, marqué « description à compléter ».

## Étape 6 : présentation
- Regroupement par calculateur, doublons fusionnés.
- Gravité : critique, à surveiller, information.

## Étape 7 : effacement (sur demande seulement)
- Confirmation du mécanicien, contact mis, moteur arrêté.
- OBD mode 04 ou UDS 0x14 FF FF FF.
- Nouvelle lecture pour vérifier.

## Étape 8 : enregistrement
- Historique : VIN, date, kilométrage, codes, calculateur, état. Synchronisé plus tard avec le serveur.
