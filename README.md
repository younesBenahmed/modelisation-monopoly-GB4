# Modélisation du Monopoly (R5.B.10, groupe GB-4)

On modélise le pion du Monopoly par une chaîne de Markov pour répondre à la question : sur quelles cases tombe-t-on le plus souvent, et pourquoi ?

**Branche `younes-secours` : version de secours du rapport.** Elle s'arrête après la comparaison avec Stewart (fin de la partie 3.4), puis « Difficultés et limites » et la conclusion. Par rapport à la branche `younes`, il n'y a plus la partie « Et sur une vraie partie ? », ni la simulation, ni la partie sur les loyers. Le code n'utilise que des boucles simples, une étape par ligne.

## Contenu

- `Rapport_modelisation_GB-4.ipynb` : le rapport, déjà exécuté (version 4 à 120 états, 123 pour la stratégie longue de sortie de prison).
- `Rapport_modelisation_GB-4.html` : le même rapport en HTML.
- `report_review.md` : la relecture du rapport (clarté, consignes, niveau BUT 3), et ce qui reste à faire par le groupe.
- `math_notions_guide.md` : les notions de maths du rapport, expliquées avec des exemples.
- `jail_states_analysis.md` : la prison avec 3 états (1er, 2e et 3e essai), et le lien avec le modèle à 123 états.

Le premier commit contient le rapport tel qu'il était avant les retours d'Alexis. Le diff entre les deux commits montre ce qui a changé.

## Lancer le notebook

```
pip install -r requirements.txt
jupyter notebook Rapport_modelisation_GB-4.ipynb
```

L'exécution complète prend moins d'une minute.
