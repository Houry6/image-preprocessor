# Image Preprocessor

Programme Python qui prend un dossier d'images et produit des images prétraitées, prêtes à être utilisées dans un futur modèle de computer vision.

> Projet d'apprentissage en cours : le code reste à écrire.

## Progression

- [ ] 1. Charger une image avec OpenCV
- [ ] 2. Comprendre les dimensions et les canaux de couleur
- [ ] 3. Convertir une image en niveaux de gris
- [ ] 4. Redimensionner une image
- [ ] 5. Normaliser les pixels avec NumPy
- [ ] 6. Manipuler plusieurs images dans un dataset
- [ ] 7. Comparer les images avant et après prétraitement
- [ ] Livrable final : un dossier d'images en entrée, des images prétraitées en sortie

## Installation

Python 3.10 ou plus récent est requis. Depuis la racine du projet :

```bash
python -m venv .venv
source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -e ".[dev]"
```

## Structure du projet

```text
├── data/
│   ├── raw/               # images originales (non versionnées)
│   └── processed/         # images prétraitées (non versionnées)
├── exercices/             # scripts d'essai pour les petits défis
├── src/image_preprocessor/
│   ├── chargement.py      # étapes 1 et 2
│   ├── transformations.py # étapes 3 à 5
│   ├── dataset.py         # étape 6
│   ├── comparaison.py     # étape 7
│   └── cli.py             # livrable final
└── tests/
```

## Tests

```bash
pytest
```
