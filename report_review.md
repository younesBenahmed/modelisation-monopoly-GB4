# Relecture du rapport Monopoly

Réponse à la demande d'Alexis : *« un rapport complet avec des notes et remarques sur la clarté, le respect des consignes, le fait qu'on voit si c'est de l'IA, si les notions sont abordables pour un BUT 3, et ce qu'on peut améliorer ».*

Comment cette relecture a été faite :

1. **Deux relecteurs indépendants** ont lu la version d'avant les corrections (`Rapport_modelisation_GB-4_avant_retours_Alexis.ipynb`). Le premier regardait la justesse des maths, le respect des consignes et le niveau BUT 3. Le second regardait la clarté, la forme et ce qui « fait IA ». Ils ne connaissaient ni les remarques d'Alexis ni les corrections prévues.
2. Le rapport a ensuite été corrigé, et cette première correction a été relue par un troisième relecteur. Le groupe l'a trouvée trop chargée et « trop IA » : 16 figures, des cartes de chaleur, beaucoup de LaTeX et 12 500 mots.
3. La correction a donc été refaite en repartant du texte d'avant (`Rapport_modelisation_GB-4.ipynb`, version actuelle). Elle se limite aux demandes d'Alexis et aux vraies erreurs relevées, et environ 80 % des phrases sont reprises telles quelles. Cette dernière version n'a pas été relue par un relecteur indépendant.
4. Chaque chiffre cité ici a été recalculé avec le code du notebook.

Les notes sur 5 sont **indicatives**. Ce ne sont pas des prévisions de la note du prof : elles servent seulement à voir où sont les points faibles.

---

## Synthèse

| Critère | Avant | Après corrections | En une phrase |
|---|:-:|:-:|---|
| Clarté | 3/5 | 4/5 | Chaque passage était clair seul, mais on se perdait entre « par lancer », « par tour » et « long terme ». C'est mieux cadré maintenant. |
| Respect des consignes | 4/5 | 4/5 | Tout est là, sauf la répartition du travail et une vraie réflexion personnelle, que seul le groupe peut écrire. |
| Justesse des maths | 4/5 | 4,5/5 | Le cœur était juste. Une explication fausse et deux lectures trompeuses ont été corrigées. |
| Notions abordables pour un BUT 3 | 3/5 | 3,5/5 | Les versions 1 et 2 et la rentabilité se défendent bien. Quelques points demandent une vraie préparation (voir partie 4). |
| « Ça ne se voit pas que c'est de l'IA » | 2/5 | 2/5 | **Les corrections ne règlent pas ce point**, puisqu'elles ont été faites de la même façon. Seul le groupe peut le régler (voir partie 3). |

Le rapport est un peu **plus long** qu'avant : environ 10 500 mots de texte contre 8 700, avec 8 figures (10 avant) et plus aucune formule LaTeX. Les ajouts sont surtout dans l'introduction (Stewart, durée d'une partie), en 2.3 (l'exemple à 2 états), en 3.1 (la loi uniforme), dans la prison longue et dans la simulation. Si c'est trop long, le tableau « Stewart contre nous » (7.3) et le paquet du site (3.3) peuvent sauter sans rien casser.

---

## 1. Clarté

### Ce qui posait problème

- **Trois grandeurs qui se mélangent.** Selon la cellule, la prison valait « 6,95 % » (probabilité de commencer un tour dessus), « 6,24 % » (part des arrêts) ou « 7,401 » (arrêts pour 100 tours). Les trois sont justes, mais rien ne disait qu'elles mesurent des choses différentes.
- **Le mot « tour ».** Il voulait dire tantôt un lancer, tantôt un tour de jeu. Alexis l'a vu aussi : « une partie, c'est pas 30 tours/lancers ».
- **On ne voyait pas les matrices.** On passait de $D$ à $P_2$, puis à $P_3$ et $Q_4$, sans jamais voir ce qui changeait dans la matrice (remarque d'Alexis).
- **La loi uniforme était expliquée par une formule.** Alexis ne l'a pas comprise, et un prof qui lit vite non plus.
- **La simulation (partie 5)** passait directement à du numpy avec des masques. Le lecteur ne voyait jamais une partie se dérouler.
- **Les outils arrivaient en bloc.** Cinq cellules de théorie (critère, Gauss, puissance itérée) avant le premier modèle.

### Ce qui a été fait

- Les trois mots « lancer », « tour de jeu » et « tour de plateau » sont définis dans l'introduction.
- Les matrices de transition sont affichées en nombres à chaque version, avec un point à la place des 0 : D × 36 en entier, les lignes 18 à 29 de P2 × 36 (celles qui changent), un extrait de P2 et de P3 en %, la ligne 0 de P3 et de Q4, et les lignes 40 à 42 de Q4L. Chaque matrice est suivie de ce qu'on y lit.
- Le diagramme de la version 3 montre la version 2 en points noirs.
- La loi uniforme est expliquée avec la colonne 20 de D (1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1, sur 36) et 1 000 pions par case. La formule ne vient qu'après.
- La simulation commence par une partie jouée en Python simple, qui affiche ce qui se passe à chaque tour (dés, cartes, prison).

### Ce qui reste

- **Une seule méthode pour la loi stationnaire.** Gauss a été retiré (demande d'Alexis). Une ligne du tableau des difficultés rappelle qu'on l'avait codé et qu'il donnait la même chose. C'est vrai, et ça peut servir à l'oral.
- **La matrice $R$ et `construire_tour` restent abstraites.** Un arbre d'un tour dessiné à la main (depuis Départ : 3+3, case 6, on rejoue, 5+2, case 13), même photographié et inséré en image, aiderait beaucoup.
- **L'argument du « modulo 20 »** (version 2) est élégant mais difficile. La personne qui le présente doit pouvoir le refaire au tableau.
- **Les trois grandeurs de la case 10** (6,95 % des tours commencés dessus, 6,24 % des arrêts, 7,4 arrêts pour 100 tours) apparaissent dans les sorties de la version 4 sans être comparées dans le texte. Il faut savoir les distinguer à l'oral.

---

## 2. Respect des consignes (diapo, slides 58 à 60)

| Consigne | État | Remarque |
|---|---|---|
| Présentation du sujet | fait | Introduction d'origine, complétée par Stewart et la durée d'une partie. |
| Difficultés rencontrées et solutions | fait | Tableau en 7.1. À enrichir avec vos vraies difficultés (voir partie 3). |
| Visuels de ce qui a été réalisé | fait | 8 figures (dés, versions 1 à 4, convergence, simulation, rentabilité), et les matrices de transition affichées en nombres à chaque version. |
| Réflexion sur les résultats | en partie | La partie 7 critique le modèle. Il manque une réflexion **personnelle** : ce qui vous a surpris, ce que vous feriez avec plus de temps. Ça ne peut venir que de vous. |
| Implémentation en Python, bibliothèques comprises | fait | numpy et matplotlib seulement. `np.linalg.eigvals` est expliqué dans le texte de 2.3 et `np.ix_` en commentaire. Préparez quand même `np.bincount` et les masques booléens de la simulation. |
| Répartition du travail | manque | Le tableau de la dernière cellule est **vide**. |
| Soutenance de 15 min avec démo | hors rapport | Pas dans le rapport. La partie jouée de 5.1 (`jouer_partie(..., afficher=8)`) fait une bonne démo en direct. |

Rappel : le rapport et la soutenance sont notés séparément. Les maths et les visuels doivent donc être dans le rapport, pas seulement à l'oral. C'est le cas.

---

## 3. Est-ce que ça se voit que c'est de l'IA ?

Soyons honnêtes : **oui**, avant comme après les corrections. La première correction le montrait encore plus (le groupe l'a trouvée « trop parfaite »). La version actuelle repart de votre texte et ajoute peu, mais ça ne remplace pas une réécriture par le groupe. Voici ce qu'a relevé le relecteur sans savoir comment le rapport avait été écrit :

- **Une seule voix sur tout le document.** Il a été écrit à quatre, mais le style est le même partout, avec le même rythme de phrases et des paragraphes qui finissent tous par une petite phrase de conclusion (« C'est un équilibre. », « On s'en sort simplement. »).
- **Tout marche du premier coup.** Environ 17 vérifications affichent `True`, et aucune n'a raté. Le seul problème (la case 30 en version 2) est réglé en une ligne.
- **Le code connaît la suite.** Par exemple `effet` renvoie dès la version 3 une information qui ne sert qu'en version 4.
- **La comparaison avec Stewart était « trop parfaite ».** Les valeurs étaient tronquées pour tomber exactement sur les siennes, sans le dire. *C'est corrigé : le texte dit maintenant qu'en arrondissant, la moitié des valeurs diffèrent de 0,01, donc que Stewart a sans doute tronqué.*

Ce qui marche vraiment, et ce qu'il ne faut pas faire :

- **Chacun réécrit avec ses mots la partie qu'il présentera.** C'est la seule vraie solution. La voix se diversifie, et chacun sait défendre sa partie à l'oral, ce qui compte le plus.
- **Raconter les vraies difficultés**, si elles ont eu lieu : une matrice fausse au début, le temps de calcul de la simulation, le choix de passer d'un modèle « par lancer » à un modèle « par tour », la carte « Reculez de 3 cases » qui tombe sur une autre case Chance... Rien d'inventé : seulement ce qui s'est vraiment passé.
- **Ne pas ajouter de fautes exprès** pour « faire humain ». Ça se voit aussi, et ça coûte des points.
- **Vérifier les consignes sur l'usage de l'IA** (AMeTICE, ou demander au prof). Si une déclaration est demandée, la faire : c'est beaucoup moins risqué qu'un rapport qu'on ne sait pas défendre.

---

## 4. Les notions sont-elles abordables pour un BUT 3 ?

Le document `math_notions_guide.md` explique chaque notion avec un exemple chiffré. Voici le niveau de chacune :

| Notion | Niveau | Où | À préparer pour l'oral |
|---|:-:|---|---|
| Loi de la somme de deux dés, espérance | facile | 1.1 | Le tableau des 36 cas. |
| Chaîne de Markov, matrice de transition | facile | 2.1 | « Pourquoi c'est une chaîne de Markov ? » |
| $\pi_n = \pi_0 P^n$, lien avec les suites géométriques | facile | 2.1 | La récurrence en deux lignes. |
| Matrice bistochastique, loi uniforme | moyen | 3.1 | L'exemple des 1 000 pions par case. |
| Puissance itérée | facile | 2.3 | Pourquoi on s'arrête à $10^{-13}$. |
| Convergence géométrique, $\lvert\lambda_2\rvert$ | **difficile** | 2.3, 3.1, 4.1 | L'exemple à 2 états (fait à la main). Pour 40 états, c'est **admis**, il faut le dire. |
| Irréductible, apériodique, théorème admis | **difficile** | 2.2 | Un exemple de chaîne périodique : un pion qui avance toujours d'une case. |
| Argument du modulo 20 (prison à 5 %) | **difficile** | 3.2 | Le plateau plié en deux. |
| Chaîne « par tour », matrice $R$ | **difficile** | 3.4 | Un arbre d'un tour, dessiné. |
| États prison 40, 41, 42 | moyen | 3.4 | Le tableau des états, et 91/36. |
| Bienaymé-Tchebychev, nombre de parties | moyen | 5.2 | D'où sort 800 000 ($1/(\alpha\varepsilon^2)$). |
| Simulation vectorisée (masques numpy) | **difficile** | 5.3 | Montrer plutôt `jouer_partie`, et dire que la version numpy fait la même chose sur 800 000 parties à la fois. |
| Espérance d'une somme, temps de rentabilité | facile | 6.1 | « Remboursé en 20 tours » est une moyenne, pas une garantie. |

---

## 5. Justesse des maths

Remarques du relecteur « maths » sur la version d'avant, et ce qu'elles sont devenues :

| Remarque | État |
|---|---|
| **L'explication des écarts sur une partie de 30 tours était fausse.** Le texte disait que les écarts viennent de ce que « la partie s'arrête au milieu d'un tour de plateau ». En fait ils viennent du départ commun sur la case 0 : le bleu ciel (cases 6, 8, 9) est à Départ ce que l'orange est à la prison. | Corrigé (4.2). Avec $T = 140$, les écarts tombent à 2 % au plus. |
| « Remboursé en 20,4 tours » se lisait comme un temps moyen, alors que c'est un rapport de moyennes. Les loyers arrivent par gros paquets, donc on peut être remboursé bien plus tôt ou bien plus tard. | Corrigé : une phrase l'explique en 6.2. |
| La partie 6.4 comparait des gains totaux pour des mises différentes (l'orange semblait 4e). | Supprimé avec la 6.4 (demande d'Alexis). |
| La simulation tire les cartes avec remise, comme le modèle : elle vérifie le code, pas l'hypothèse. Et « on perd seulement le lien entre deux tirages » était inexact, puisqu'un vrai paquet tourne en boucle tous les 16 tirages. | Corrigé : la phrase de 3.3 dit maintenant qu'on perd l'ordre des cartes. La première correction simulait aussi de vrais paquets (écart de 0,00015, du niveau du bruit de simulation), mais cette section a été retirée pour alléger. |
| L'écart simulation contre théorie n'était comparé qu'à ε. | Pas repris : la comparaison aux écarts-types de la première correction a été retirée pour alléger. |
| Les valeurs de Stewart sont tronquées, pas arrondies. | Corrigé (voir partie 3). |
| Les groupes étaient classés tantôt par moyenne par case, tantôt par somme. | Pas repris : la version 2 classe par moyenne par case, la version 4 par somme. À dire à l'oral : pour les loyers, c'est la somme qui compte. |
| La convergence n'était jamais chiffrée. | Corrigé : rapport dₙ₊₁ / dₙ = 0,930 en 3.1, graphique en échelle log en 4.1, |λ₂| = 0,930 (version 1), 0,751 (courte), 0,800 (longue), et les 373 itérations sont expliquées. |
| Les gares ne sont pas dans la rentabilité, alors que la Gare de Lyon est très visitée. | Pas fait. Le calcul donne environ 32 tours pour 4 gares, plus lent que le meilleur temps de chaque groupe. Une ligne suffirait si vous voulez l'ajouter. |
| « Si $x$ est solution, $2x$ aussi » (dans la partie Gauss). | Sans objet, Gauss a été retiré. |

Le troisième relecteur avait relu la première correction et relevé 22 points. Ceux qui portaient sur du texte gardé dans la version actuelle y ont été reportés :

- **Une conclusion trop générale.** L'orange n'est le plus vite remboursé qu'à partir de 3 maisons. Avec 2 maisons ou moins, c'est le bleu foncé, mais en 50 tours ou plus.
- **Deux imprécisions de maths.**
  - Une loi stationnaire doit avoir une somme égale à 1 : sinon, si π est solution de πP = π, 2π l'est aussi.
  - Les deux conditions du théorème servent à l'unicité et à la convergence, pas à l'existence.
- **Une incohérence sur Stewart.** Son premier article utilise un seul dé, pas deux. Le texte explique maintenant que 0,964² ≈ 0,930 : lancer deux dés revient à lancer deux fois un dé.

Les autres portaient sur des passages de la première correction qui n'existent plus (écarts-types de la simulation, citation de Friddell, phrase de la partie 7 sur les parties de 15 tours).

---

## 6. Ce qui a été corrigé, remarque par remarque

| Remarque d'Alexis | Ce qui a changé | Où |
|---|---|---|
| Loi du pion après n lancers : suite géométrique, à démontrer | Récurrence pour πₙ = π₀ × Pⁿ, parallèle avec uₙ = u₀ × qⁿ, exemple à 2 états fait à la main (uₙ − 0,4 = 0,6 × 0,5ⁿ), puis rapport dₙ₊₁ / dₙ = 0,930 et graphique en échelle log sur le Monopoly. | 2.1, 2.3, 3.1, 4.1 |
| Une seule méthode de calcul | On garde la puissance itérée, avec une phrase pour dire pourquoi. Gauss n'est plus qu'une ligne dans les difficultés. | 2.3, 7.1 |
| Une partie dure 25 à 30 tours de plateau | Vocabulaire lancer / tour de jeu / tour de plateau. T = 140 tours de jeu, vérifié par simulation (27,6 tours de plateau en moyenne). | Intro, 4, 5.1 |
| Loi uniforme pas comprise | Colonne 20 de D, 1 000 pions par case, puis la formule. La matrice D × 36 est affichée en entier. | 3.1 |
| Prison : payer ou attendre | La sous-partie « Avec la stratégie longue » est complétée. Même classement des groupes avec les deux stratégies. Le vrai choix dépend de l'argent et du moment de la partie. | 3.4, 7.2 |
| Afficher les matrices et les changements | Matrices affichées en nombres à chaque version (voir partie 1), chacune suivie de ce qu'on y lit. Version 2 en points noirs sur le diagramme de la version 3. | 3.1 à 3.4 |
| Présenter Stewart au début | Ses deux articles de 1996 sont présentés dans l'introduction, en deux paragraphes. | Intro |
| Regard critique, comparer avec l'autre modèle | Limites complétées (prison, cartes, argent, durée), et petit tableau « Stewart contre nous ». | 7.2, 7.3 |
| 3 lignes et 3 colonnes pour la prison | Tableau des états 40, 41 et 42, durée moyenne 91/36, lignes 40 à 42 de la matrice, et document séparé `jail_states_analysis.md`. | 3.4 |
| Retirer la partie 6 | Condensée plutôt que retirée (choix validé) : la 6.4 est supprimée. | 6 |
| Partie 5 pas compréhensible | Réécrite : une partie jouée et affichée (5.1), Bienaymé-Tchebychev en texte simple (5.2), puis la version rapide expliquée, avec les deux stratégies de prison (5.3). | 5 |
| Manque de clarté | Voir partie 1. | Partout |

---

## 7. Ce qui reste à faire par le groupe

Par ordre d'importance :

1. **Remplir la répartition du travail** (dernière cellule). C'est demandé, et le tableau est vide.
2. **Chacun relit et réécrit avec ses mots la partie qu'il présente**, en vérifiant qu'il sait refaire chaque calcul (voir partie 3).
3. **Écrire 5 à 10 lignes de réflexion personnelle** dans la conclusion : ce qui vous a surpris, ce que vous feriez avec plus de temps.
4. **La durée d'une partie : à vérifier.** Le rapport prend 25 à 30 tours de plateau, soit $T = 140$ tours de jeu, selon l'estimation du groupe. Deux points :
   - l'introduction attribue à M. Morancey « une trentaine de tours ». Il faut savoir ce qu'il voulait dire : des tours de jeu par joueur, ou des tours de plateau ? Ce n'est pas la même chose, puisqu'un tour de plateau fait environ 5 tours de jeu. Ne gardez la phrase que si vous êtes sûrs de ce qu'il a dit ;
   - la seule source chiffrée trouvée, [une grande simulation de parties entre robots aux règles officielles (gamesdecoded, GitHub)](https://github.com/gamesdecoded/monopoly-simulator), donne une médiane de 147 tours de jeu au total à 4 joueurs. Ça fait environ **37 tours de jeu par joueur**, donc 7 à 8 tours de plateau, bien moins que 25 à 30. Ça colle mieux avec « une trentaine de tours » du prof, compté en tours de jeu. Si vous changez d'avis, il suffit de mettre `T = 37` (ou `T = 30`) dans la cellule de la partie 4 et de relancer : puis de mettre à jour les chiffres cités dans le texte. Le texte de 4.2 donne déjà les écarts pour une partie de 30 tours (jusqu'à +9 %). Avec T = 37, les écarts entre la vraie partie et le long terme iraient jusqu'à +7,6 % (bleu ciel) et -4,6 % (bleu foncé) : la conclusion « la loi stationnaire décrit bien la partie » tiendrait encore, mais à 8 % près au lieu de 2 %. L'orange resterait le groupe le plus visité, mais le bleu ciel passerait devant le vert.
5. **Recenser les cartes de votre boîte** et vérifier `CHANCE_FR` et `CAISSE_FR` (version 3). C'est la collecte de données promise dans le sujet, et le rapport le dit encore au futur (« Il faudra aussi vérifier avec notre boîte »).
6. **Relancer le notebook en entier sur votre machine** avant de le rendre. Comptez environ une minute, à cause des 800 000 parties simulées.
7. *(Facultatif)* Ajouter les gares à la rentabilité. Dessiner l'arbre d'un tour pour expliquer $R$.

---

## 8. Questions que le prof risque de poser

| Question | Réponse courte |
|---|---|
| Qu'est-ce que la période ? Donnez une chaîne périodique. | Un pion qui avance toujours d'une case revient sur sa case tous les 40 lancers : sa loi tourne en rond. Si $P^n > 0$ pour un $n$, on peut revenir en $n$ et en $n + 1$ pas, donc ce n'est pas possible. |
| Pourquoi 373 itérations pour $D$ ? | L'écart est multiplié par $\lvert\lambda_2\rvert$ = 0,930 à chaque pas. Pour descendre à $10^{-13}$, il faut quelques centaines de pas. |
| Votre simulation tire avec remise comme le modèle : qu'a-t-elle prouvé ? | Que les matrices sont bien construites, pas que l'hypothèse est bonne. Pour tester le tirage avec remise, il faudrait simuler de vrais paquets : on l'a essayé, et ça ne change rien de visible (écart de 0,00015), mais ce n'est pas dans le rapport. |
| Avec quelle probabilité est-on vraiment remboursé au bout de 20 tours ? | 20 tours, c'est quand le loyer **moyen** égale le coût. Les loyers arrivent par paquets d'environ 1 000, donc ça dépend beaucoup de la chance. Le relecteur a simulé : environ 4 fois sur 10 seulement au bout de 21 tours pour l'orange avec hôtels. |
| Le sujet annonçait 123 états. Pourquoi 40 ou 43 ? | On regarde le pion au début de chaque tour, quand le compteur de doubles vaut 0. On a vérifié que la chaîne à 123 états donne exactement les mêmes résultats (voir `jail_states_analysis.md`). |
| Pourquoi l'orange ? | La prison est la case la plus visitée, et en sortant on fait le plus souvent 6 à 9 : 14 fois sur 36 sur une case orange. |
| C'est connu, votre sujet ? | Oui, Stewart l'a étudié en 1996, et c'est ce qui nous permet de valider notre modèle. Notre apport : l'édition française, les deux stratégies de prison, une partie de durée finie, la vérification par simulation et la rentabilité. |
