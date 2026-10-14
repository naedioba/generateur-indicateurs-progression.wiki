# Outils associés

Le Générateur fait partie d'une petite chaîne d'outils pour personnaliser les images de progression d'un écran, par exemple celui de l'imprimante 3D Creality Ender-3 V3 SE.

| Étape | Outil | Rôle |
| --- | --- | --- |
| 1 | **Générateur d'indicateurs de progression** | Crée de zéro une série de 101 images de cercle ou de barre (0 à 100 %) |
| 2 (au besoin) | **Recolorer les indicateurs de progression** | Change les couleurs d'une série existante (cercles ou barres) en gardant sa forme |
| 3 | [**TJC TFT Tool**](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish) | Extrait les images du fichier `tjc.tft` de l'écran, puis le reconstruit avec vos nouvelles images |

## Exemple : écran de l'Ender-3 V3 SE

1. Dans le Générateur, cliquez sur **Modèle Creality (92 × 92)** : les noms deviennent `2527_92x92.png` à `2627_92x92.png`, comme dans l'écran d'origine.
2. Réglez les couleurs et le texte, puis générez les 101 images.
3. Avec [TJC TFT Tool](https://github.com/naedioba/TJC_TFT_Tools_Ender-3_V3_SE/releases/tag/v1.0.0_on_publish), extrayez les images du fichier `tjc.tft` d'origine, remplacez les images 2527 à 2627 par les vôtres, puis reconstruisez et vérifiez le fichier.
4. Installez-le sur l'imprimante en suivant la procédure de mise à jour de l'écran.

Gardez toujours une copie du fichier `tjc.tft` d'origine pour pouvoir revenir en arrière. Les couleurs unies se compressent généralement mieux que les dégradés ; surveillez la marge restante indiquée par TJC TFT Tool.
