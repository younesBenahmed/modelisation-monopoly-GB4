# Les 3 états « prison » : analyse

Réponse à la question d'Alexis : *« on peut rajouter 3 colonnes et 3 lignes dans la matrice pour implémenter la prison, la première pour un tour en prison, la deuxième pour deux tours, la troisième pour trois tours. Qu'est-ce que l'IA en pense ? »*

Tous les chiffres viennent du notebook `Rapport_modelisation_GB-4.ipynb` (version du 2 décembre), ou du code de l'annexe en bas de page.

---

## En bref

- **L'idée est bonne. C'est la méthode classique.** En 1996, les lecteurs de Ian Stewart faisaient exactement ça : dans « Monopoly Revisited », la prison devient « une suite de trois cases virtuelles », de « juste arrivé en prison » à « doit sortir au prochain tour ».
- **Elle est déjà dans notre code**, mais elle était mal expliquée. `construire_tour(..., "longue")` ajoute les états 40, 41 et 42, et la matrice $Q_{4L}$ fait $43 \times 43$. La sous-partie « Avec la stratégie longue », à la fin de la partie 3.4 du rapport, l'explique maintenant avec un tableau des états, la durée moyenne en prison et les lignes 40 à 42 de la matrice.
- Ces 3 états ne servent **que** si l'on attend un double pour sortir (stratégie « longue »). Si l'on paie tout de suite (stratégie « courte »), on n'en a pas besoin.
- Ce qui change : on passe 11 % des tours en prison au lieu de 0, les arrêts sur la case 10 doublent presque (11,6 % au lieu de 6,2 %), et tous les groupes perdent environ 7 % d'arrêts. Mais **le classement des groupes ne change pas** : l'orange reste premier.
- Il ne faut pas confondre les deux usages des doubles :
  1. pendant un tour normal, un double fait rejouer, et au 3e double on va en prison ;
  2. en prison, un double fait sortir, sans rejouer.

  On peut traiter le premier « par lancer » (120 états) ou « par tour » (40 états). On a vérifié que les deux donnent exactement les mêmes résultats.

---

## 1. Pourquoi il faut ajouter des états

Une chaîne de Markov exige que **l'état actuel suffise pour prévoir la suite**. Le passé ne doit pas compter.

Avec la stratégie « attendre un double », la règle est la suivante :
- 1er tour en prison : double → on sort. Sinon on reste.
- 2e tour en prison : double → on sort. Sinon on reste.
- 3e tour en prison : double → on sort. Sinon on **paie et on sort quand même**.

Si l'état est seulement « case 10 », on ne sait pas si le pion est au 1er, au 2e ou au 3e essai. Or la probabilité de sortir n'est pas la même : 1/6 aux deux premiers essais, 1 au troisième. La suite dépend alors du passé (depuis combien de tours on est là), donc **ce n'est plus une chaîne de Markov**.

La solution est de **mettre dans l'état ce qu'il faut retenir**. On remplace « en prison » par trois états :

| État | Signification |
|:-:|---|
| 40 | en prison, prochain essai = 1er |
| 41 | en prison, prochain essai = 2e |
| 42 | en prison, prochain essai = 3e (le dernier) |

La case 10 reste dans la matrice : elle représente la **simple visite** (on s'arrête sur la case 10 sans être envoyé en prison).

C'est le même principe que pour les doubles : quand la case ne suffit plus, on agrandit l'état.

---

## 2. Les transitions, ligne par ligne

### Entrer en prison

Depuis n'importe quelle case, être **envoyé** en prison mène à l'état 40, et pas à la case 10. Il y a trois façons d'y être envoyé : la case 30, une carte « Allez en prison », ou un 3e double.

### Le bloc « prison → prison »

On ne regarde ici que les transitions entre les états 40, 41 et 42 :

$$
\begin{array}{c|ccc}
 & 40 & 41 & 42 \\ \hline
40 & 0 & 5/6 & 0 \\
41 & 0 & 0 & 5/6 \\
42 & 0 & 0 & 0
\end{array}
$$

Depuis 40 ou 41, pas de double (30 cas sur 36) : on passe à l'essai suivant. Depuis 42, on sort toujours.

### Les lignes de sortie

**Depuis l'état 40 ou 41**, chacun des 6 doubles a la probabilité 1/36. On avance alors de la somme, qui est forcément **paire**, et on ne rejoue pas :

| Double | 1-1 | 2-2 | 3-3 | 4-4 | 5-5 | 6-6 | pas de double |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Somme | 2 | 4 | 6 | 8 | 10 | 12 | |
| Arrivée | 12 Électricité | 14 Rue de Paradis | **16 Mozart** | **18 Saint-Michel** | 20 Parc gratuit | 22 Chance | état suivant |
| Probabilité | 1/36 | 1/36 | 1/36 | 1/36 | 1/36 | 1/36 | 30/36 |

Sur la case 22 (Chance), on tire ensuite une carte, comme d'habitude. Avec la carte « Allez en prison », on retourne dans l'état 40.

**Depuis l'état 42**, on sort dans tous les cas : sur un double, ou en payant. On avance alors de la somme $S$, avec la loi habituelle des dés : la case $10 + s$ avec la probabilité $P(S = s)$, de 1/36 pour la case 12 à 6/36 pour la case 17.

Chaque ligne a bien une somme de 1 : $30/36 + 6 \times 1/36 = 1$ pour les états 40 et 41, et la loi de $S$ pour l'état 42. La matrice reste stochastique.

### Remarque sur l'orange

En sortant sur un double, on tombe sur une case paire, donc 2 fois sur 6 sur une case orange (16 ou 18). La stratégie longue ne détruit donc pas l'avantage de l'orange. Au 3e essai, on retrouve la loi complète, où 6, 8 et 9 (orange) font 14/36.

---

## 3. Combien de temps reste-t-on en prison ?

On note $N$ le nombre de tours passés en prison :

| $N$ | 1 | 2 | 3 |
|---|:-:|:-:|:-:|
| Comment | double au 1er essai | raté puis double | raté deux fois (on sort au 3e quoi qu'il arrive) |
| Probabilité | $\frac{1}{6} = \frac{6}{36}$ | $\frac{5}{6} \times \frac{1}{6} = \frac{5}{36}$ | $\frac{5}{6} \times \frac{5}{6} = \frac{25}{36}$ |

Vérification : $6 + 5 + 25 = 36$.

$$E[N] = 1 \times \frac{6}{36} + 2 \times \frac{5}{36} + 3 \times \frac{25}{36} = \frac{6 + 10 + 75}{36} = \frac{91}{36} \approx 2{,}53 \text{ tours}$$

Le notebook retrouve 91/36 à partir de la matrice $Q_{4L}$.

À retenir pour l'oral : **en attendant un double, on passe en moyenne 2,5 tours en prison, et 7 fois sur 10 on finit par payer au 3e tour** (25/36 ≈ 69 %).

---

## 4. Ce que ça change dans les résultats

Chiffres du notebook (loi stationnaire du modèle par tour) :

| | Payer tout de suite (courte, 40 états) | Attendre un double (longue, 43 états) |
|---|:-:|:-:|
| Tours commencés réellement en prison | 0 % | 10,99 % |
| Part des arrêts sur la case 10 | 6,24 % | 11,57 % |
| Lancers par tour en moyenne | 1,1865 | 1,1657 |
| $\lvert\lambda_2\rvert$ (vitesse de convergence) | 0,751 | 0,800 |
| Tour à partir duquel moins de 1 % de la probabilité est mal placée | 15 | 19 |

Arrêts pour 100 tours, par groupe :

| Groupe | Courte | Longue | Variation |
|---|:-:|:-:|:-:|
| Orange | 10,42 | 9,65 | −7,4 % |
| Rouge | 10,32 | 9,47 | −8,3 % |
| Jaune | 9,56 | 8,84 | −7,5 % |
| Vert | 9,18 | 8,51 | −7,3 % |
| Rose | 8,94 | 8,33 | −6,8 % |
| Bleu ciel | 8,30 | 7,68 | −7,4 % |
| Marron | 5,72 | 5,29 | −7,6 % |
| Bleu foncé | 5,64 | 5,23 | −7,2 % |

Explication : en prison, on « perd » des tours sans avancer. Tous les groupes reçoivent donc un peu moins d'arrêts, à peu près dans la même proportion, et le **classement reste identique**.

La simulation de 800 000 parties de 140 tours avec la stratégie longue confirme la matrice $Q_{4L}$ : l'écart sur les positions est au plus de 0,001, et l'écart relatif sur les arrêts au plus de 0,13 %.

---

## 5. Et les doubles ? Deux façons de construire la chaîne

Pendant un tour normal, les doubles posent le même problème que la prison. Après deux doubles, un troisième envoie en prison : il faut donc retenir combien de doubles on a déjà faits. Il y a deux solutions.

**(a) La chaîne « par lancer ».** L'état est le couple (case, nombre de doubles déjà faits dans le tour), avec 0, 1 ou 2 doubles. Ça fait $40 \times 3 = 120$ états, plus les 3 états prison pour la stratégie longue : **123 états**. C'est le modèle de B. Li, et c'est aussi celui de notre fiche de sujet.

**(b) La chaîne « par tour », celle du rapport.** On regarde le pion au début de chaque tour, quand le compteur de doubles vaut toujours 0. La case suffit (40 états, ou 43 avec la prison longue), et les doubles sont traités à l'intérieur du tour par un arbre de probabilités. La matrice $R$ compte les arrêts.

### On a vérifié que les deux donnent la même chose

On a construit les chaînes (a) (le code est en annexe) et comparé la part des arrêts sur chaque case avec le modèle (b) :

| | Par lancer | Par tour | Plus grand écart sur les 40 cases |
|---|:-:|:-:|:-:|
| Stratégie courte | 120 états, case 10 : 6,2375 % | 40 états, case 10 : 6,2375 % | $1{,}4 \times 10^{-13}$ |
| Stratégie longue | 123 états, case 10 : 11,5709 % | 43 états, case 10 : 11,5709 % | $1{,}2 \times 10^{-13}$ |

Les écarts sont des erreurs d'arrondi de l'ordinateur. Les deux constructions décrivent donc **exactement le même jeu**, et c'est une vérification de plus de notre arbre de probabilités.

### Laquelle garder ?

| | Par lancer (120 ou 123 états) | Par tour (40 ou 43 états) |
|---|---|---|
| Taille de la matrice | 15 129 coefficients | 1 849 coefficients |
| Construction | simple : une ligne = un lancer | plus délicate : un arbre de 3 lancers au plus |
| Unité | le lancer (il faut convertir pour une partie) | le tour de jeu, l'unité naturelle d'une partie |
| Arrêts sur les cases | directement la loi stationnaire | il faut la matrice $R$ |

**Recommandation : garder le modèle par tour dans le rapport**, puisqu'il est déjà fait, vérifié et adapté à une partie de 140 tours. À l'oral, on peut dire qu'on connaît la version à 123 états et qu'on a vérifié qu'elle donne les mêmes résultats. Si le groupe veut l'ajouter, le code de l'annexe tient en une cellule. Ça rallongerait le rapport, donc à mettre seulement s'il reste de la place.

---

## 6. Les limites : pourquoi on ne peut pas aller beaucoup plus loin

- **Le choix entre payer et attendre n'est pas une règle fixe.** Dans une vraie partie, on sort vite au début pour acheter des propriétés. À la fin, on reste en prison pour éviter les loyers, et on continue à toucher les siens. Stewart le dit dans « Monopoly Revisited » : ce choix dépend de la psychologie du joueur, et le processus n'est plus markovien. On ne peut que comparer les deux stratégies extrêmes, et c'est ce qu'on fait.
- **Une stratégie qui change en cours de partie** (sortir vite pendant les 20 premiers tours, puis attendre) reste faisable : on utiliserait $Q_4$ pour les premiers tours et $Q_{4L}$ ensuite, avec $\mu_{t+1} = \mu_t Q_t$. La matrice dépend alors du tour. C'est une piste d'extension, pas indispensable.
- **La carte « libéré de prison ».** Pour la modéliser, il faudrait savoir si le joueur l'a en main, donc doubler les états (avec ou sans la carte). On l'a ignorée, et on le dit dans les limites du rapport.
- **L'argent.** Payer coûte 50 €, et on ne modélise pas l'argent. C'est la raison de fond pour laquelle on ne peut pas dire quelle stratégie est « la meilleure » : il faudrait un modèle de l'argent et des adversaires.

---

## 7. Ce qu'on peut dire à l'oral (30 secondes)

> « En prison, on peut payer ou attendre un double. Si on attend, il faut savoir depuis combien de tours on est en prison, parce qu'au 3e essai on doit payer : la case ne suffit plus, donc on ajoute 3 états à la matrice, qui passe de 40 à 43 états. On reste alors en moyenne 91/36, soit environ 2,5 tours en prison. Les chiffres changent (on passe 11 % des tours en prison), mais le classement des groupes reste le même. Le vrai choix dépend de l'argent et du moment de la partie, ce qui sort d'une chaîne de Markov. »

---

## Annexe : le code de la chaîne « par lancer » (120 ou 123 états)

Cette cellule réutilise `effet`, `CHANCE_FR`, `CAISSE_FR`, `PRISON`, `loi_stationnaire`, `construire_tour` et `f4` du notebook. Elle est à coller après la sous-partie « Avec la stratégie longue » (partie 3.4).

```python
def chaine_par_lancer(strategie):
    # État (case c, d doubles déjà faits dans le tour) -> numéro 3*c + d, pour d = 0, 1, 2.
    # Stratégie longue : 3 états de plus, 120, 121, 122 = en prison, 1er, 2e, 3e essai.
    n = 123 if strategie == "longue" else 120
    P = np.zeros((n, n))
    case_de = [s // 3 for s in range(120)] + [PRISON] * 3     # case où se trouve le pion dans chaque état
    entree_prison = 120 if strategie == "longue" else 3 * PRISON
    effets = [effet(k, CHANCE_FR, CAISSE_FR) for k in range(40)]
    for c in range(40):
        for d in range(3):
            a = 3 * c + d
            for d1 in range(1, 7):
                for d2 in range(1, 7):
                    double = (d1 == d2)
                    if double and d == 2:                       # 3e double : prison
                        P[a][entree_prison] = P[a][entree_prison] + 1 / 36
                        continue
                    for (q, c2, en_prison) in effets[(c + d1 + d2) % 40]:
                        if en_prison:
                            b = entree_prison
                        elif double:
                            b = 3 * c2 + d + 1                  # on rejoue : un double de plus
                        else:
                            b = 3 * c2                          # fin du tour : compteur remis à 0
                        P[a][b] = P[a][b] + q / 36
    if strategie == "longue":
        for e in range(3):                                      # états 120, 121, 122
            a = 120 + e
            for d1 in range(1, 7):
                for d2 in range(1, 7):
                    if d1 == d2 or e == 2:                      # on sort (double, ou on paie au 3e essai)
                        for (q, c2, en_prison) in effets[(PRISON + d1 + d2) % 40]:
                            b = 120 if en_prison else 3 * c2
                            P[a][b] = P[a][b] + q / 36
                    else:                                       # raté : essai suivant
                        P[a][a + 1] = P[a][a + 1] + 1 / 36
    return P, case_de


for strategie, f in [("courte", f4), ("longue", f4L)]:
    P, case_de = chaine_par_lancer(strategie)
    pi = loi_stationnaire(P, afficher=False)
    parts = np.zeros(40)                                        # part des lancers qui finissent sur chaque case
    for s in range(len(pi)):
        parts[case_de[s]] = parts[case_de[s]] + pi[s]
    print(strategie, P.shape, "| stochastique :", est_stochastique(P),
          "| plus grand écart avec le modèle par tour :", np.abs(parts - f / f.sum()).max())
```

Sortie attendue : `courte (120, 120)` et `longue (123, 123)`, stochastiques, avec un écart de l'ordre de $10^{-13}$.
