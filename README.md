# Modélisation du Monopoly (R5.B.10, groupe GB-4)

On modélise le pion du Monopoly par une chaîne de Markov pour répondre à deux questions : sur quelles cases tombe-t-on le plus souvent, et quelles propriétés vaut-il mieux acheter ?

## Contenu

- `Rapport_modelisation_GB-4.ipynb` : le rapport, déjà exécuté.
- `report_review.md` : la relecture du rapport (clarté, consignes, niveau BUT 3), et ce qui reste à faire par le groupe.
- `math_notions_guide.md` : les notions de maths du rapport, expliquées avec des exemples.
- `jail_states_analysis.md` : la prison avec 3 états (1er, 2e et 3e essai), et le lien avec le modèle à 123 états.

Le premier commit contient le rapport tel qu'il était avant les retours d'Alexis. Le diff entre les deux commits montre ce qui a changé.

## Lancer le notebook

```
pip install -r requirements.txt
jupyter notebook Rapport_modelisation_GB-4.ipynb
```

L'exécution complète prend environ trois minutes et demie, à cause des trois simulations de 200 000 parties de la partie 5 (une boucle simple, avec `random`).
