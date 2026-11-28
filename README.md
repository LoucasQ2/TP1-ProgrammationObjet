# TP1 — Programmation orientée objet (C++)

Premier travail pratique du cours de **programmation orientée objet** au cégep (février 2024),
fait en équipe par **Samy et Loucas**.

> 🇬🇧 *First object-oriented programming assignment (C++, CEGEP, 2024): `Point` and `Rect` classes
> that draw coloured shapes in the Windows console from a file of points.*

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Windows console](https://img.shields.io/badge/Windows_Console-0078D4?style=flat-square&logo=windows&logoColor=white)

## Ce que fait le projet

- **`Point`** : un point avec des coordonnées `x`, `y` et une couleur. Il sait s'afficher dans la
  console (`draw`) à sa position, dans sa couleur, et s'imprimer sous la forme `(x, y) couleur` (`print`).
- **`Rect`** : un rectangle défini par un `Point` d'origine, une largeur et une hauteur (composition d'objets).
- **`mesFonctions`** : positionnement du curseur dans la console (`goToXY`), lecture d'un fichier
  de points au format `(x, y) couleur`, et affichage de la forme complète.

Notions travaillées : classes, encapsulation, constructeurs (par défaut, avec paramètres, de copie),
destructeur, accesseurs/mutateurs, composition, flux (`ifstream`, `ostream`).

## Structure

```
Code/
├── main.cpp          # Point d'entrée (petit test des classes)
├── Point.h / .cpp    # Classe Point
├── Rect.h / .cpp     # Classe Rect
└── mesFonctions.h / .cpp   # Console Windows + lecture de fichier
```

## Compiler et lancer

Le projet utilise l'API console de Windows (`windows.h`), il faut donc **Windows**.

- **Visual Studio** : créer un projet console C++ vide, ajouter les fichiers de `Code/`, puis lancer (F5).
- **Ligne de commande (MinGW)** :
  ```
  g++ Code/*.cpp -o tp1.exe
  tp1.exe
  ```

Les fichiers sont encodés en Windows-1252 (accents dans les commentaires).
