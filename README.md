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

La première version est une application desktop en Python, avec une interface en PySide6 (licence LGPL). Les bibliothèques proposées sont décrites dans [conception/bibliotheques-desktop.md](conception/bibliotheques-desktop.md).

Les câbles retenus sont des câbles J2534 (pass-thru) : prise OBD-II 16 broches côté véhicule, USB côté PC. Voir [conception/01-connexion.md](conception/01-connexion.md).

## Organisation du dépôt

- `cahier-des-charges/` : cahier des charges v1.0 du 6 octobre 2026 et ses mises à jour
- `conception/` : documents de conception (voir ci-dessous)
- `src/` : code (pont Python CAN en premier)

## Conception

- [01 Connexion](conception/01-connexion.md) : couche de connexion au véhicule par câble J2534
- [02 Interfaces utilisateur](conception/02-interfaces-utilisateur.md) : écrans de l'application
- [03 Algorithme VIN](conception/03-algorithme-vin.md) : lecture et décodage du VIN
- [04 Algorithme codes défaut](conception/04-algorithme-codes-defaut.md) : lecture, effacement et relecture des codes défaut
- [Bibliothèques desktop](conception/bibliotheques-desktop.md) : bibliothèques Python retenues

## État du projet

Conception en cours. Les documents de `conception/` sont des brouillons à valider. Aucun code n'est encore publié.

## Licence

Licence : MIT, voir [LICENSE](LICENSE). L'interface utilise PySide6, sous licence LGPL.
