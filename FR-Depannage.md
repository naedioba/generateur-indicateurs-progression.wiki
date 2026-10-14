# Dépannage

| Message ou symptôme | Cause | Solution |
| --- | --- | --- |
| « Windows a protégé votre ordinateur » | Programme non signé numériquement | Informations complémentaires, puis Exécuter quand même |
| L'antivirus bloque ou supprime le .exe | Faux positif courant pour les programmes empaquetés avec PyInstaller | Autorisez le fichier dans l'antivirus, ou utilisez la version Python |
| « Valeur invalide : … » | Un champ contient une valeur impossible (texte, nombre négatif, couleur mal écrite) | Corrigez le champ indiqué |
| Le texte dépasse de l'anneau ou de la barre | Taille du texte trop grande pour la forme | Réduisez la taille du texte |
| Le texte apparaît dans une police simple et minuscule | Police introuvable (version Python sans le dossier `polices`) | Replacez le dossier `polices` à côté du programme |
| Le fond transparent n'est pas conservé | Format JPG ou BMP choisi | Choisissez le format PNG |
| « ModuleNotFoundError » | Bibliothèque ou fichier moteur absent (version Python) | Lancez `python -m pip install pillow` et gardez `moteur_generateur.py` à côté du programme |
