# CARVITAL

Dossier de conception du logiciel CARVITAL (diagnostic auto et moto via OBD-II).

CARVITAL sert au diagnostic et au suivi de la santé des véhicules, auto et moto, par la prise OBD-II. Il s'adresse aux mécaniciens et aux garages.

## Ce que fait CARVITAL

- Connexion au véhicule par un câble J2534 (OBD-II vers USB)
- Lecture du VIN et fiche du véhicule (marque, modèle, année, moteur, kilométrage)
- Scan des calculateurs (ECU) et lecture des codes défaut, avec effacement sur confirmation
- Données en direct des capteurs, en courbes, avec enregistrement
- Rapports de diagnostic en PDF et historique par véhicule
- Fonctionnement hors ligne, avec synchronisation vers le serveur du garage

## Version desktop en premier

La première version est une application desktop en Python (interface PySide6). Les bibliothèques proposées sont décrites dans [conception/bibliotheques-desktop.md](conception/bibliotheques-desktop.md).

Les câbles retenus sont des câbles J2534 (pass-thru) : prise OBD-II 16 broches côté véhicule, USB côté PC. Voir [conception/01-connexion.md](conception/01-connexion.md).

## Organisation du dépôt

- `cahier-des-charges/` : cahier des charges v1.0 du 6 octobre 2026 et ses mises à jour
- `conception/` : architecture, modules, modèle de données, synchro hors ligne, câble
  - [01-connexion.md](conception/01-connexion.md) : couche de connexion au véhicule
  - [02-interfaces-utilisateur.md](conception/02-interfaces-utilisateur.md) : écrans de l'application
  - [bibliotheques-desktop.md](conception/bibliotheques-desktop.md) : bibliothèques Python proposées
- `src/` : code (pont Python CAN en premier)

## État du projet

Conception en cours. Les documents de `conception/` sont des brouillons à valider. Aucun code n'est encore publié.

## Licence

MIT, voir [LICENSE](LICENSE).
