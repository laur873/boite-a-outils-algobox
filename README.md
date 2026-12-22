# Boîte à outils AlgoBox

Projet de Culture Numérique 3 (2A), par Laura Wellnitz.

## Contexte

Ce projet regroupe cinq petits algorithmes écrits avec AlgoBox. Il sert de support pour apprendre à suivre un projet avec Git et GitHub.

## Objectifs

- Écrire des algorithmes simples, lisibles et testés.
- Garder l'historique du travail avec des commits réguliers.
- Documenter le projet pour qu'une autre personne puisse l'utiliser.

## Fonctionnalités

| Fichier (dans `src/`) | Rôle | Exemple |
|---|---|---|
| `nombre_premier.algo` | Dit si un entier est premier, sinon donne son plus petit diviseur | 91 → divisible par 7 |
| `pgcd_ppcm.algo` | Calcule le PGCD (algorithme d'Euclide) et le PPCM | 48 et 36 → 12 et 144 |
| `second_degre.algo` | Résout ax² + bx + c = 0 dans R, même si a = 0 | 1, -5, 6 → 2 et 3 |
| `statistiques.algo` | Donne la moyenne, la médiane, le minimum et le maximum d'une série de notes | 12, 15.5, 8, 14 → moyenne 12.375, médiane 13 |
| `juste_prix.algo` | Jeu : trouver un nombre entre 1 et 100 en 7 essais. Une valeur hors limites ne compte pas | |

## Versions

- **v1.0** : première version des cinq algorithmes.
- **v1.1** : ajout de la médiane, prise en compte du cas a = 0 et contrôle des essais dans le jeu.

## Technologies

- AlgoBox 1.1.1
- Git et GitHub

## Ouvrir et exécuter

1. Installer AlgoBox : https://www.xm1math.net/algobox/
2. Télécharger le projet : `git clone` suivi de l'adresse du dépôt, ou bouton **Code > Download ZIP** sur GitHub.
3. Ouvrir un fichier du dossier `src/` : clic droit > **Ouvrir avec** > AlgoBox.
4. Cliquer sur **Tester Algorithme**, puis sur **Lancer Algorithme**.
5. Saisir les valeurs demandées et valider avec Entrée. Les décimaux s'écrivent avec un point (`15.5`).

**Si le fichier n'apparaît pas dans AlgoBox :** le menu *Ouvrir* n'affiche que les fichiers `.alg`. Il suffit de renommer une copie du fichier de `.algo` en `.alg` : le contenu est identique.
