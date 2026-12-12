# CARVITAL Desktop : couche de connexion (brouillon, à valider avec Florent)

## Étapes
1. Détection du câble : lister les ports série (pyserial list_ports), reconnaître le câble par son identifiant USB.
2. Ouverture : python-OBD, protocole et débit détectés automatiquement.
3. Vérification : tension batterie, puis lecture du VIN (mode 09).
4. États suivis : déconnecté, recherche, connecté, contact coupé, erreur, avec reconnexion automatique.

## Choix du câble (décidé)
Florent (12/12/2026) : câbles J2534 (pass-thru). Ni ELM327, ni puce STN.

## Conséquences pour le logiciel
- J2534 est une API Windows : chaque câble fournit une DLL (PassThruOpen, PassThruConnect, PassThruReadMsgs, PassThruWriteMsgs, PassThruStartMsgFilter, PassThruIoctl).
- Le registre Windows liste les câbles J2534 installés : le logiciel les propose dans un menu.
- Accès depuis Python par un module maison en ctypes sur la DLL.
- Beaucoup de DLL J2534 sont en 32 bits : à vérifier selon le câble (sinon Python 32 bits ou petit processus pont 32 bits).
- Protocoles couverts : CAN, ISO 15765, ISO 9141 (K-Line), ISO 14230 (KWP2000), J1850.
- python-OBD ne sert plus (il parle ELM327) : les modes OBD standard sont codés dans CARVITAL, udsoncan + can-isotp restent pour le scan des calculateurs.
- Motos et véhicules d'avant l'OBD-II : adaptateurs de prise selon la marque.

## Interface commune
Une interface « Transport » unique ; première version : J2534. Le reste du logiciel ne dépend pas du câble.

## Écran de connexion
Choix du câble J2534 installé, protocole, tension, VIN, bouton Connecter, journal des erreurs.
