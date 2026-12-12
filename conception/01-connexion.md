# CARVITAL Desktop : couche de connexion (brouillon, à valider avec Florent)

## Étapes
1. Détection du câble : lister les ports série (pyserial list_ports), reconnaître le câble par son identifiant USB.
2. Ouverture : python-OBD, protocole et débit détectés automatiquement.
3. Vérification : tension batterie, puis lecture du VIN (mode 09).
4. États suivis : déconnecté, recherche, connecté, contact coupé, erreur, avec reconnexion automatique.

## Interface commune
Une interface « Transport » unique, avec deux versions :
- ELM327 (python-OBD) pour les câbles OBD classiques
- CAN brut (python-can) pour le pont CAN
Le reste du logiciel ne dépend pas du câble.

## Écran de connexion
Port, protocole, tension, VIN, bouton Connecter, journal des erreurs.

## Choix du câble
Florent (12/12/2026) : l'ELM327 n'est pas fiable (certains véhicules ne passent pas). Pas de puce STN non plus.
À décider : interface CAN directe (python-can) et solution pour la K-Line, ou câble que Florent a en tête.
