# CARVITAL Desktop (Python) : bibliothèques proposées

À valider avec Florent. Version desktop en premier.

## Communication avec le véhicule
- pywin32 / winreg : liste des câbles J2534 installés dans le registre Windows
- ctypes (inclus dans Python) : accès à la DLL J2534 du câble
- modes OBD-II standard (PID, DTC, VIN) codés dans CARVITAL (python-OBD retiré : il ne parle que l'ELM327)
- python-can : lecture et envoi des trames CAN brutes (pont CAN)
- can-isotp + udsoncan : dialogue UDS avec chaque calculateur (scan de tous les ECU, codes défaut constructeur)
- cantools : décodage des trames avec des fichiers DBC

## Interface
- PySide6 : interface desktop (choix de Florent, 12/12/2026 ; licence LGPL, gratuite, compatible open source et vente)
- pyqtgraph : courbes des données en temps réel

## Données et synchro hors ligne
- SQLite + SQLAlchemy : base locale
- pydantic : modèles et validation des données
- httpx : synchro REST JSON avec le serveur

## Rapports et outils
- reportlab : rapports de diagnostic en PDF
- PyInstaller : installateur Windows
- pytest : tests
