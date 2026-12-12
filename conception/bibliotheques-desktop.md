# CARVITAL Desktop (Python) : bibliothèques proposées

À valider avec Florent. Version desktop en premier.

## Communication avec le véhicule
- pyserial : liaison série avec le câble OBD-II USB-C
- python-OBD (obd) : commandes OBD-II standard (PID, DTC mode 03/07/0A, VIN mode 09)
- python-can : lecture et envoi des trames CAN brutes (pont CAN)
- can-isotp + udsoncan : dialogue UDS avec chaque calculateur (scan de tous les ECU, codes défaut constructeur)
- cantools : décodage des trames avec des fichiers DBC

## Interface
- PySide6 (Qt) : interface desktop
- pyqtgraph : courbes des données en temps réel

## Données et synchro hors ligne
- SQLite + SQLAlchemy : base locale
- pydantic : modèles et validation des données
- httpx : synchro REST JSON avec le serveur

## Rapports et outils
- reportlab : rapports de diagnostic en PDF
- PyInstaller : installateur Windows
- pytest : tests
