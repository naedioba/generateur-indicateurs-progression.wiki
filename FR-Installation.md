# Installation

Téléchargez la dernière version sur la page des [Releases](https://github.com/naedioba/generateur-indicateurs-progression/releases).

Deux versions existent : un programme Windows prêt à l'emploi (.exe), et une version Python pour les autres systèmes ou pour modifier le code.

### Version Windows (.exe) — recommandée

Aucune installation : décompressez l'archive et double-cliquez sur `Generateur progression.exe`. Python n'est pas nécessaire ; le manuel et les polices sont intégrés au programme. L'archive contient aussi les fichiers de licence `LICENSE` (logiciel) et `LICENCE_DejaVu.txt` (polices).

Au premier lancement, Windows SmartScreen peut afficher « Windows a protégé votre ordinateur », car le programme n'est pas signé numériquement. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

### Version Python

1. Installez Python 3 depuis python.org, en cochant **Add python.exe to PATH**.
2. Installez la bibliothèque nécessaire avec `python -m pip install pillow`.
3. Placez tous les fichiers du logiciel dans un même dossier, puis lancez `python generateur_progression.py` ou double-cliquez sur ce fichier.

| Fichier | Rôle |
| --- | --- |
| `generateur_progression.py` | Le programme à lancer (interface) |
| `moteur_generateur.py` | Le dessin des cercles et des barres |
| `polices\` | Les polices DejaVu utilisées pour le texte, et leur licence |
| `aide\` | Le manuel, en français et en anglais |
| `icone.ico` | Icône de la fenêtre (facultative) |
| `LICENSE` | Le texte de la licence GNU GPL version 3 |
