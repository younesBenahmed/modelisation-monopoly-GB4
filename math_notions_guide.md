# Les notions de maths du projet Monopoly, expliquées simplement

Ce document reprend les notions de maths du rapport. Chacune suit le même plan : **l'idée**, **un exemple fait à la main**, **où elle sert dans le projet**, et **ce que le prof peut demander**. Tous les calculs des exemples ont été vérifiés en Python.

---

## Avant de commencer : trois façons de compter le temps

Le piège le plus courant est de mélanger les unités de temps.

| Unité | Ce que c'est | Ordre de grandeur |
|---|---|---|
| un **lancer** | on lance les deux dés une fois | 7 cases en moyenne |
| un **tour de jeu** | le tour d'un joueur : 1, 2 ou 3 lancers (doubles) | ≈ 1,19 lancer ≈ 8,3 cases |
| un **tour de plateau** | le pion fait le tour des 40 cases | au moins $40 / 8{,}3 \approx 4{,}8$ tours de jeu ; environ 5,1 en réalité (la prison et les cartes font reculer), soit environ 6 lancers |

Le groupe estime qu'une partie dure 25 à 30 tours de plateau, soit environ 140 tours de jeu ($T = 140$ dans le rapport). Ici, « tour » tout court veut dire tour de jeu.

---

## 1. Variable aléatoire et loi de la somme de deux dés

**L'idée.** Une variable aléatoire est un nombre qui dépend du hasard, ici la somme $S$ des deux dés. Sa **loi** est la liste de ses valeurs possibles avec leurs probabilités. On l'obtient en comptant : les 36 couples (dé 1, dé 2) ont tous la probabilité $\frac{1}{36}$.

**Exemple à la main.** La somme pour chaque couple (ligne = dé 1, colonne = dé 2) :

| + | 1 | 2 | 3 | 4 | 5 | 6 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **1** | 2 | 3 | 4 | 5 | 6 | 7 |
| **2** | 3 | 4 | 5 | 6 | 7 | 8 |
| **3** | 4 | 5 | 6 | 7 | 8 | 9 |
| **4** | 5 | 6 | 7 | 8 | 9 | 10 |
| **5** | 6 | 7 | 8 | 9 | 10 | 11 |
| **6** | 7 | 8 | 9 | 10 | 11 | 12 |

Les sommes égales sont sur une même diagonale. On compte et on divise par 36 :

| Somme $s$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Nombre de cas | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |
| $P(S = s)$ | 1/36 | 2/36 | 3/36 | 4/36 | 5/36 | 6/36 | 5/36 | 4/36 | 3/36 | 2/36 | 1/36 |

- **Un double** : la diagonale (1,1), …, (6,6), soit 6 cas. $P(\text{double}) = \frac{6}{36} = \frac{1}{6}$.
- **Trois doubles de suite** : les lancers sont indépendants (notion 3), donc $\left(\frac{1}{6}\right)^3 = \frac{1}{216} \approx 0{,}46\,\%$.

**Dans le projet.** Chaque ligne de la matrice des dés $D$ (version 1) contient cette loi, décalée. En sortant de prison (case 10), on tombe sur l'orange (16, 18, 19) avec 6, 8 ou 9 : $\frac{5 + 5 + 4}{36} = \frac{14}{36} \approx 39\,\%$. Le $\frac{1}{216}$ sert à tester le code de la version 4.

**Le prof peut demander.** *« Pourquoi compter 36 cas et pas 11 sommes ? »* Ce sont les 36 couples qui sont équiprobables, pas les sommes : le 7 s'obtient de 6 façons, le 2 d'une seule.

---

## 2. L'espérance (la moyenne)

**L'idée.** L'espérance $E[X] = \sum_x x \, P(X = x)$ est la valeur moyenne de $X$ sur un très grand nombre d'essais. Propriété clé, la **linéarité** : $E[X + Y] = E[X] + E[Y]$, **toujours**, même si $X$ et $Y$ dépendent l'une de l'autre.

**Exemple 1.** Un dé donne en moyenne $\frac{1 + 2 + \dots + 6}{6} = 3{,}5$. Par linéarité, $E[S] = 3{,}5 + 3{,}5 = 7$. Avec la loi : $\frac{2 \times 1 + 3 \times 2 + \dots + 12 \times 1}{36} = \frac{252}{36} = 7$.

**Exemple 2 : le nombre moyen de lancers par tour** (doubles seulement, sans prison ni cartes). On note $N$ ce nombre :

- pas de double au 1er lancer : $N = 1$, probabilité $\frac{5}{6} = \frac{30}{36}$ ;
- un double puis pas de double : $N = 2$, probabilité $\frac{1}{6} \times \frac{5}{6} = \frac{5}{36}$ ;
- deux doubles : $N = 3$, probabilité $\frac{1}{36}$ (le 3e lancer termine le tour de toute façon).

$$E[N] = 1 \times \frac{30}{36} + 2 \times \frac{5}{36} + 3 \times \frac{1}{36} = \frac{43}{36} \approx 1{,}194$$

Par linéarité, c'est encore plus rapide : on fait toujours le 1er lancer, le 2e avec la probabilité $\frac{1}{6}$ et le 3e avec la probabilité $\frac{1}{36}$, donc $E[N] = 1 + \frac{1}{6} + \frac{1}{36} = \frac{43}{36}$.

**Dans le projet.** $\frac{43}{36}$ sert de test pour la matrice « par tour ». Avec toutes les règles, on trouve un peu moins (1,1865). Un tour fait donc environ $1{,}19 \times 7 \approx 8{,}3$ cases. Le loyer moyen (notion 15) est aussi une espérance.

**Le prof peut demander.**

- *« Pourquoi moins que 43/36 avec toutes les règles ? »* Être envoyé en prison arrête le tour, même juste après un double.
- *« La linéarité demande-t-elle l'indépendance ? »* Non, c'est la variance d'une somme qui en a besoin.

---

## 3. Indépendance, probabilités conditionnelles, probabilités totales

**L'idée.**

- $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ est la probabilité de $A$ **sachant** $B$ : on ne garde que les cas où $B$ est vrai.
- $A$ et $B$ sont **indépendants** si savoir $B$ ne change rien pour $A$. Alors $P(A \cap B) = P(A) \, P(B)$ : on multiplie.
- **Probabilités totales** : si on découpe les situations en cas $B_1, \dots, B_k$ qui ne se chevauchent pas, $P(A) = \sum_i P(A \mid B_i) \, P(B_i)$. C'est une moyenne des cas, pondérée par leurs probabilités.

**Exemples à la main.**

1. Parmi les 5 couples de somme 8, un seul est un double, (4,4). Donc $P(\text{double} \mid S = 8) = \frac{1/36}{5/36} = \frac{1}{5}$, alors que $P(\text{double} \mid S = 7) = 0$. Le double et la somme ne sont **pas** indépendants.
2. Deux lancers successifs sont indépendants : « double puis pas double » a la probabilité $\frac{1}{6} \times \frac{5}{6} = \frac{5}{36}$.
3. Le pion est en case 10 avec la probabilité 0,6, en case 12 avec la probabilité 0,4. Pour arriver en 19, il faut faire 9 depuis 10 ($\frac{4}{36}$), ou 7 depuis 12 ($\frac{6}{36}$) :

$$P(\text{arriver en } 19) = 0{,}6 \times \frac{4}{36} + 0{,}4 \times \frac{6}{36} = \frac{4{,}8}{36} = \frac{2}{15} \approx 0{,}133$$

**Dans le projet.** Les dés sont supposés équilibrés et indépendants : dans l'arbre d'un tour (version 4), la probabilité d'une branche est le produit le long du chemin ($\frac{1}{36}$ par lancer, $\frac{1}{16}$ par carte). Les probabilités totales donnent la loi après un lancer (notion 7) et le produit $D \times C$ (notion 6).

**Le prof peut demander.** *« Les tirages de cartes sont-ils indépendants ? »* Pas dans le vrai jeu, où la carte repart sous le paquet. On suppose un tirage avec remise ($\frac{1}{16}$ par carte). Ce qu'on perd, c'est l'ordre des cartes : dans le vrai jeu, elles reviennent dans le même ordre tous les 16 tirages. Le rapport ne le teste pas : sa simulation tire elle aussi avec remise.

---

## 4. Chaîne de Markov

**L'idée.** Une suite d'états aléatoires $X_0, X_1, X_2, \dots$ est une **chaîne de Markov** si le prochain état ne dépend que de l'état actuel, pas du chemin suivi pour y arriver :

$$P(X_{n+1} = j \mid X_n = i, X_{n-1}, \dots, X_0) = P(X_{n+1} = j \mid X_n = i) = P_{ij}$$

**Exemples.** Le hamster du TP : ce qu'il fera demain dépend seulement de ce qu'il fait aujourd'hui. Le pion avec les dés seuls : $X_{n+1} = (X_n + S_{n+1}) \bmod 40$, où le lancer $S_{n+1}$ est tiré à neuf, indépendamment du passé.

**Avec les doubles, la case ne suffit plus.** Deux joueurs sont sur la case 5. Le premier commence son tour, le second vient de faire deux doubles. S'ils font un double, le premier rejoue et le second va en prison. Même case, avenir différent : la position après chaque lancer n'est plus une chaîne de Markov. Le remède consiste à **agrandir l'état**, pour y mettre toute l'information utile :

- solution A : l'état est (case, nombre de doubles déjà faits), soit $40 \times 3 = 120$ états, plus la prison ;
- solution B, celle du rapport : on regarde le pion **au début de chaque tour**. Le compteur de doubles vaut alors 0, et la case suffit : 40 états, matrice $Q$ ;
- si le joueur attend un double pour sortir de prison (stratégie longue, 3 essais au plus), il faut savoir à quel essai il en est : on ajoute 3 états « en prison, 1er, 2e ou 3e essai », soit 43 états.

**Exemple : la durée d'un séjour en prison** (stratégie longue). Il dure 1 tour avec un double au 1er essai ($\frac{1}{6}$), 2 tours si on rate puis on réussit ($\frac{5}{6} \times \frac{1}{6} = \frac{5}{36}$), et sinon 3 tours ($\frac{25}{36}$), car on sort de toute façon au 3e essai :

$$E[\text{durée}] = 1 \times \frac{1}{6} + 2 \times \frac{5}{36} + 3 \times \frac{25}{36} = \frac{6 + 10 + 75}{36} = \frac{91}{36} \approx 2{,}53 \text{ tours}$$

(Une carte qui renvoie en prison juste à la sortie commence un nouveau séjour.)

**Le prof peut demander.** *« Pourquoi est-ce une chaîne de Markov ? »* Ce qui se passe pendant un tour dépend seulement de la case de départ, et des dés et des cartes de ce tour, tirés à neuf. C'est pour garder cette propriété malgré les doubles qu'on regarde le pion au début de chaque tour.

---

## 5. Matrice de transition, matrice stochastique, produits à la main

**L'idée.** On range les $P_{ij}$ dans un tableau : **ligne** $i$ = état de départ, **colonne** $j$ = état d'arrivée. La matrice est **stochastique** : coefficients positifs ou nuls, et chaque **ligne** a une somme égale à 1, car depuis $i$ on arrive forcément quelque part. La loi du pion est un **vecteur ligne** $\pi$, de somme 1.

**Exemple : un hamster** (nombres inventés, pas ceux du TP), de matrice $H$ :

| depuis ↓ / vers → | Dort | Mange | Joue |
|---|:-:|:-:|:-:|
| **Dort** | 0,6 | 0,3 | 0,1 |
| **Mange** | 0,5 | 0 | 0,5 |
| **Joue** | 0,4 | 0,2 | 0,4 |

*Vecteur × matrice.* Aujourd'hui, il dort ou mange, une chance sur deux : $\pi = (0{,}5 ;\ 0{,}5 ;\ 0)$. Chaque coordonnée de $\pi H$ est le vecteur multiplié par **une colonne** :

- Dort : $0{,}5 \times 0{,}6 + 0{,}5 \times 0{,}5 + 0 \times 0{,}4 = 0{,}55$
- Mange : $0{,}5 \times 0{,}3 + 0{,}5 \times 0 + 0 \times 0{,}2 = 0{,}15$
- Joue : $0{,}5 \times 0{,}1 + 0{,}5 \times 0{,}5 + 0 \times 0{,}4 = 0{,}30$

Donc $\pi H = (0{,}55 ;\ 0{,}15 ;\ 0{,}30)$ : la moitié de la ligne Dort plus la moitié de la ligne Mange.

*Matrice × matrice.* $(H^2)_{ij} = \sum_k H_{ik} H_{kj}$ : la ligne $i$ de la première matrice, multipliée par la colonne $j$ de la seconde. De Dort à Dort en 2 jours, en passant par chaque activité possible le jour intermédiaire :

$$(H^2)_{\text{Dort, Dort}} = \underbrace{0{,}6 \times 0{,}6}_{D \to D \to D} + \underbrace{0{,}3 \times 0{,}5}_{D \to M \to D} + \underbrace{0{,}1 \times 0{,}4}_{D \to J \to D} = 0{,}36 + 0{,}15 + 0{,}04 = 0{,}55$$

$$H^2 = \begin{pmatrix} 0{,}55 & 0{,}20 & 0{,}25 \\ 0{,}50 & 0{,}25 & 0{,}25 \\ 0{,}50 & 0{,}20 & 0{,}30 \end{pmatrix}$$

$H^2$ est encore stochastique, et $(P^n)_{ij}$ est en général la probabilité d'aller de $i$ à $j$ en $n$ pas.

**Dans le projet.** Toutes les matrices sont testées par la même fonction : coefficients positifs ou nuls, lignes de somme 1.

**Le prof peut demander.** *« Pourquoi le vecteur est-il à gauche ? »* Pour arriver en $j$, on additionne sur les cases de départ $i$, donc sur la colonne $j$ : $\pi_{n+1}(j) = \sum_i \pi_n(i) \, P_{ij}$, c'est-à-dire $\pi_n P$ avec $\pi_n$ en ligne.

---

## 6. Un lancer en deux temps : $P = D \times C$

**L'idée.** Avec les règles, un lancer se fait en deux étapes : les dés amènent le pion sur une case $k$ (matrice $D$), puis la case $k$ peut l'envoyer ailleurs (matrice $C$, où $C_{kj}$ est la probabilité de finir en $j$ quand on arrive en $k$). Pour aller de $i$ à $j$, on additionne sur les cases intermédiaires $k$ (probabilités totales) :

$$P_{ij} = \sum_k D_{ik} \, C_{kj} = (D \times C)_{ij}$$

On utilise le fait que l'effet de la case d'arrivée ne dépend pas de la case de départ.

**Exemple : un mini-plateau.** 4 cases (0, 1, 2, 3) en rond. On lance une pièce : pile, on avance de 1 ; face, de 2. La case 3 est « Allez en prison » et envoie en case 1. On note $D_m$, $C_m$ et $P_m$ ses matrices.

| $D_m$ | vers 0 | vers 1 | vers 2 | vers 3 |
|---|:-:|:-:|:-:|:-:|
| **depuis 0** | 0 | 1/2 | 1/2 | 0 |
| **depuis 1** | 0 | 0 | 1/2 | 1/2 |
| **depuis 2** | 1/2 | 0 | 0 | 1/2 |
| **depuis 3** | 1/2 | 1/2 | 0 | 0 |

$C_m$ est l'identité (on reste où on arrive), sauf la ligne 3, qui vaut $(0, 1, 0, 0)$. Un coefficient à la main, « partir de 2 et finir en 1 » :

$$(P_m)_{21} = D_{20} C_{01} + D_{21} C_{11} + D_{22} C_{21} + D_{23} C_{31} = \tfrac{1}{2} \times 0 + 0 \times 1 + 0 \times 0 + \tfrac{1}{2} \times 1 = \tfrac{1}{2}$$

En clair : depuis 2, il faut faire pile (on arrive en 3), puis aller en prison. Au total, multiplier par $C_m$ ajoute la colonne 3 de $D_m$ à sa colonne 1 et vide la colonne 3 :

| $P_m$ | vers 0 | vers 1 | vers 2 | vers 3 |
|---|:-:|:-:|:-:|:-:|
| **depuis 0** | 0 | 1/2 | 1/2 | 0 |
| **depuis 1** | 0 | 1/2 | 1/2 | 0 |
| **depuis 2** | 1/2 | 1/2 | 0 | 0 |
| **depuis 3** | 1/2 | 1/2 | 0 | 0 |

**Dans le projet.** $P_2 = D \times C_2$ (la case 30 envoie en 10), puis $P_3 = D \times C_3$, qui contient aussi les cartes. Le produit reste stochastique : $\sum_j (DC)_{ij} = \sum_k D_{ik} \sum_j C_{kj} = \sum_k D_{ik} = 1$.

**Le prof peut demander.**

- *« Pourquoi un produit ? »* Les deux étapes se suivent : on multiplie les probabilités le long d'un chemin et on additionne sur les chemins, ce qui est la définition du produit matriciel.
- *« Comment savez-vous que c'est juste ? »* Avec les cartes américaines, on retrouve au centième les valeurs publiées par Stewart, et la simulation, qui n'utilise aucune matrice, donne la même chose.

---

## 7. La loi du pion après $n$ lancers : $\pi_n = \pi_0 P^n$

**L'idée.** Par probabilités totales, $\pi_{n+1} = \pi_n P$. En répétant : $\pi_n = \pi_0 P^n$. C'est la récurrence d'une **suite géométrique**, $u_{n+1} = q \, u_n$ qui donne $u_n = u_0 \, q^n$ : la matrice $P$ joue le rôle de la raison $q$.

**Exemple 1 : le mini-plateau sans prison** ($D_m$), en partant de la case 0 :

| $n$ | case 0 | case 1 | case 2 | case 3 |
|:-:|:-:|:-:|:-:|:-:|
| 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 1/2 | 1/2 | 0 |
| 2 | 1/4 | 0 | 1/4 | 1/2 |
| 3 | 3/8 | 3/8 | 1/8 | 1/8 |
| 4 | 1/8 | 1/4 | 3/8 | 1/4 |

Par exemple, $\pi_2 = \frac{1}{2} \times (\text{ligne 1 de } D_m) + \frac{1}{2} \times (\text{ligne 2 de } D_m) = \frac{1}{2}\left(0, 0, \tfrac{1}{2}, \tfrac{1}{2}\right) + \frac{1}{2}\left(\tfrac{1}{2}, 0, 0, \tfrac{1}{2}\right) = \left(\tfrac{1}{4}, 0, \tfrac{1}{4}, \tfrac{1}{2}\right)$. Les probabilités se rapprochent de $\frac{1}{4}$.

**Exemple 2 : une chaîne à 2 états**, A et B :

$$P = \begin{pmatrix} 0{,}7 & 0{,}3 \\ 0{,}2 & 0{,}8 \end{pmatrix}$$

On note $a = 0{,}3$ (de A vers B), $b = 0{,}2$ (de B vers A), et $u_n = \pi_n(A)$, avec $u_0 = 1$. Par probabilités totales :

$$u_{n+1} = 0{,}7 \, u_n + 0{,}2 \, (1 - u_n) = 0{,}5 \, u_n + 0{,}2$$

C'est une suite arithmético-géométrique. Son point fixe vérifie $\ell = 0{,}5 \, \ell + 0{,}2$, donc $\ell = 0{,}4$. En soustrayant, $u_{n+1} - 0{,}4 = 0{,}5 \, (u_n - 0{,}4)$ : l'écart est géométrique de raison 0,5, et

$$u_n - 0{,}4 = 0{,}6 \times 0{,}5^n$$

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|
| $u_n$ | 1 | 0,7 | 0,55 | 0,475 | 0,4375 | 0,41875 |
| $u_n - 0{,}4$ | 0,6 | 0,3 | 0,15 | 0,075 | 0,0375 | 0,01875 |

L'écart est divisé par 2 à chaque pas. Retiens ce 0,5, égal à $1 - a - b$ : il revient dans la notion 11.

**Dans le projet.** On suit la loi du pion depuis la case Départ, lancer après lancer, ou tour après tour avec $\mu_{t+1} = \mu_t Q$, pour étudier une vraie partie et pas seulement le long terme.

**Le prof peut demander.** *« Pourquoi ne pas calculer $P^n$ ? »* Multiplier le vecteur par $P$ coûte $40 \times 40 = 1\,600$ multiplications par pas, contre $40^3 = 64\,000$ pour un produit de deux matrices. Le résultat est le même.

---

## 8. Matrice bistochastique : pourquoi la loi uniforme est stationnaire

**L'idée.** Une matrice est **bistochastique** si ses lignes **et** ses colonnes ont une somme égale à 1.

- Ligne de somme 1 : chaque case **distribue** tous ses pions, aucun ne disparaît.
- Colonne de somme 1 : chaque case **reçoit** au total l'équivalent d'une case pleine.

Si toutes les cases ont autant de pions, elles en ont donc encore autant après un coup.

**Exemple : 1 000 pions par case sur le mini-plateau** (matrice $D_m$, sans prison). Chaque pion lance sa pièce :

- les 1 000 pions de la case 0 : 500 vont en 1, 500 en 2 ;
- ceux de la case 1 : 500 en 2, 500 en 3 ;
- ceux de la case 2 : 500 en 3, 500 en 0 ;
- ceux de la case 3 : 500 en 0, 500 en 1.

La case 2 reçoit 500 pions de la case 0 et 500 de la case 1, soit 1 000. Chaque case en reçoit 1 000 : la répartition n'a pas changé, et $\left(\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4}\right)$ est stationnaire.

Où est la colonne ? La colonne 2 de $D_m$, $(\frac{1}{2}, \frac{1}{2}, 0, 0)$, dit ce que chaque case envoie vers la case 2. Les pions qui arrivent en 2 sont

$$1000 \times \tfrac{1}{2} + 1000 \times \tfrac{1}{2} + 1000 \times 0 + 1000 \times 0 = 1000 \times (\text{somme de la colonne } 2) = 1000$$

Avec $m$ pions par case, la case $j$ en reçoit donc $m \times (\text{somme de la colonne } j)$. Si cette somme vaut 1, elle garde son nombre ; plus de 1, elle se remplit ; moins de 1, elle se vide.

**Contre-exemple : avec la prison** ($P_m$, notion 6). Les colonnes de $P_m$ ont pour sommes 1, 2, 1 et 0. Après un coup, la case 1 (la prison) a 2 000 pions et la case 3 n'en a plus. La loi uniforme n'est plus stationnaire.

**La formule du rapport.** Avec des proportions, la loi uniforme sur $N$ cases est $u = \left(\frac{1}{N}, \dots, \frac{1}{N}\right)$ et

$$(uP)_j = \sum_i \frac{1}{N} P_{ij} = \frac{1}{N} \times (\text{somme de la colonne } j)$$

Donc $uP = u$ exactement quand toutes les colonnes ont une somme égale à 1. Les lignes disent que $P$ est une matrice de transition, les colonnes disent que l'uniforme est stationnaire.

**Dans le projet : les dés seuls.** La ligne $i$ de $D$ contient la loi de $S$ (on va de $i$ vers $i + 2, \dots, i + 12$). La colonne $j$ contient la même loi, lue à l'envers : on arrive en $j$ depuis $j - 2, \dots, j - 12$ (modulo 40), avec les probabilités $P(S = 2), \dots, P(S = 12)$. Sa somme vaut 1. Avec 1 000 pions par case, la case 17 reçoit $1000 \times \frac{1}{36}$ pions de la case 15, $1000 \times \frac{2}{36}$ de la case 14, …, $1000 \times \frac{1}{36}$ de la case 5 : $1000 \times \frac{36}{36} = 1000$. Chaque case vaut $\frac{1}{40} = 2{,}5\,\%$. Avec « Allez en prison », la colonne 10 de $P_2$ a une somme égale à 2 et la colonne 30 une somme nulle : c'est la règle qui casse l'égalité, pas les dés.

**Le prof peut demander.** *« La loi uniforme est-elle la seule loi stationnaire ? »* Le caractère bistochastique dit seulement qu'elle **est** stationnaire. L'unicité vient du théorème de la notion 10, avec $D^4 > 0$.

---

## 9. La loi stationnaire : $\pi P = \pi$

**L'idée.** Une **loi stationnaire** est un vecteur ligne $\pi$, à coefficients positifs ou nuls et de somme 1, tel que $\pi P = \pi$. Si le pion suit la loi $\pi$, il la suit encore après un pas : c'est un équilibre. Deux lectures :

- **avec beaucoup de pions** : les pourcentages par case ne bougent plus, car il arrive sur chaque case autant de pions qu'il en part ;
- **avec un seul pion, très longtemps** : $\pi(j)$ est la part du temps passée sur la case $j$. C'est le sens du TP hamster.

**Exemple 1 : la chaîne à 2 états.** Avec $\pi = (0{,}4 ;\ 0{,}6)$ :

$$\pi P = (0{,}4 \times 0{,}7 + 0{,}6 \times 0{,}2 ;\ 0{,}4 \times 0{,}3 + 0{,}6 \times 0{,}8) = (0{,}28 + 0{,}12 ;\ 0{,}12 + 0{,}48) = (0{,}4 ;\ 0{,}6)$$

Avec 400 pions en A et 600 en B, $400 \times 0{,}3 = 120$ passent de A à B et $600 \times 0{,}2 = 120$ de B à A : les flux s'équilibrent. Pour trouver $\pi$, on écrit $\pi(A) = 0{,}7 \, \pi(A) + 0{,}2 \, \pi(B)$, donc $0{,}3 \, \pi(A) = 0{,}2 \, \pi(B)$, et avec $\pi(A) + \pi(B) = 1$ on trouve $\pi(A) = \frac{0{,}2}{0{,}5} = 0{,}4$.

**Exemple 2 : le hamster de la notion 5.** $\pi = \left(\frac{10}{19}, \frac{4}{19}, \frac{5}{19}\right) \approx (52{,}6\,\% ;\ 21{,}1\,\% ;\ 26{,}3\,\%)$. Pour la 1re coordonnée : $\frac{10}{19} \times 0{,}6 + \frac{4}{19} \times 0{,}5 + \frac{5}{19} \times 0{,}4 = \frac{6 + 2 + 2}{19} = \frac{10}{19}$. Ce hamster dort 52,6 % du temps.

**Dans le projet.** Dés seuls : 2,5 % partout. Avec « Allez en prison » : la prison à 5 %. Avec les cartes : environ 5,9 %, suivie par Henri-Martin, la Gare de Lyon et Départ. Modèle complet par tour : la case 10 reçoit environ 6,2 % des arrêts. Sur 40 cases, on calcule $\pi$ par la puissance itérée (notion 11).

**Le prof peut demander.**

- *« Dans la version 2, que veut dire $\pi(10) = 5\,\%$ ? »* Sur une très longue partie, le pion finit 5 % de ses lancers sur la case 10.
- *« Pourquoi ne pas résoudre le système $\pi P = \pi$ ? »* On pourrait, mais une équation est en trop (elles sont liées, car les lignes de $P$ somment à 1) et il faut la remplacer par $\sum_i \pi(i) = 1$. La puissance itérée est plus simple, et donne en plus la vitesse de convergence.

---

## 10. Irréductible, apériodique : quand la loi stationnaire est unique et atteinte

**L'idée.**

- **Irréductible** : on peut aller de n'importe quel état à n'importe quel autre, en un certain nombre de pas.
- **Apériodique** : pas de rythme imposé. La **période** d'un état est le PGCD des nombres de pas qui permettent d'y revenir ; elle doit valoir 1 partout.
- **Théorème (admis)** : une chaîne à nombre fini d'états, irréductible et apériodique, a **une seule** loi stationnaire $\pi$, et $\pi_n$ converge vers $\pi$ **quel que soit le départ**.
- **Critère** : s'il existe $n$ tel que **tous** les coefficients de $P^n$ sont strictement positifs, la chaîne est irréductible et apériodique. En effet, on va de partout à partout en $n$ pas, et aussi en $n + 1$ pas (un pas quelconque, puis $n$). La période divise donc $n$ et $n + 1$, donc leur différence, 1.

**Exemples.** Le hamster : $H$ a un 0 (de Mange à Mange), mais $H^2$ (notion 5) n'a que des coefficients strictement positifs. Le mini-plateau : en 3 coups de pièce, on avance de 3, 4, 5 ou 6 cases, ce qui donne modulo 4 les restes 3, 0, 1 et 2. $D_m^3$ n'a donc que des coefficients strictement positifs, contrairement à $D_m^2$.

**Contre-exemple : un pion qui alterne.** Deux cases, et le pion change de case à chaque pas :

$$P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$$

Depuis la case 0 : $\pi_0 = (1, 0)$, $\pi_1 = (0, 1)$, $\pi_2 = (1, 0)$… La loi ne converge jamais, alors que $\left(\frac{1}{2}, \frac{1}{2}\right)$ est stationnaire ! La période vaut 2, et $P^n$ vaut tantôt $I$, tantôt $P$ : jamais tous ses coefficients strictement positifs. Une loi stationnaire peut donc exister sans que le pion s'en approche.

**Dans le projet.**

- Dés seuls : $D^4 > 0$. En 4 lancers, on avance de 8 à 48 cases : 41 valeurs qui se suivent, assez pour les 40 cases. En 3 lancers, seulement les 31 valeurs de 6 à 36.
- Avec « Allez en prison », le critère échoue : on ne finit jamais un lancer sur la case 30, donc sa colonne est nulle dans toutes les puissances. Comme $\pi(30) = 0$, on retire cette case et on applique le critère aux 39 autres.

**Le prof peut demander.** *« L'unicité de $\pi$, vous la démontrez ? »* Non, le théorème est admis. On vérifie ses hypothèses avec le critère, par exemple $D^4 > 0$.

---

## 11. La puissance itérée et la vitesse de convergence

**L'idée.** On part du pion sur Départ et on répète $\pi \leftarrow \pi P$ jusqu'à ce que le vecteur ne bouge presque plus. Le théorème garantit la convergence vers $\pi$.

```python
pi = depart(len(P))                       # (1, 0, ..., 0)
ecart = 1
while ecart > 1e-13:
    nouveau = np.matmul(pi, P)
    ecart = np.abs(nouveau - pi).max()
    pi = nouveau
```

**À quelle vitesse ?** À chaque pas, l'écart à $\pi$ est multiplié à peu près par le même nombre $|\lambda_2|$, comme une suite géométrique.

**Le minimum sur les valeurs propres.** $\lambda$ est une **valeur propre** de $P$ s'il existe un vecteur ligne $x$ non nul tel que $xP = \lambda x$ : multiplier $x$ par la matrice revient à le multiplier par le nombre $\lambda$.

- $\pi P = \pi$ : $\pi$ est un vecteur propre pour la valeur propre 1.
- Pour une matrice stochastique, toutes les valeurs propres vérifient $|\lambda| \le 1$ (admis), et sous les hypothèses du théorème, seule la valeur propre 1 a un module égal à 1.
- L'idée de la preuve : on écrit $\pi_0 = \pi + (\text{des morceaux le long des autres vecteurs propres})$. À chaque pas, $\pi$ ne bouge pas et chaque morceau est multiplié par sa valeur propre. Le morceau qui disparaît le moins vite est celui de la plus grande des autres, $|\lambda_2|$. ($\lambda_2$ peut être complexe : on prend son module.)

**Exemple : la chaîne à 2 états, à la main.**

- Avec $x = (1 ;\ -1)$ : $xP = (0{,}7 - 0{,}2 ;\ 0{,}3 - 0{,}8) = (0{,}5 ;\ -0{,}5) = 0{,}5 \, x$. Donc $\lambda_2 = 0{,}5 = 1 - a - b$.
- $\pi_0 = (1 ;\ 0) = (0{,}4 ;\ 0{,}6) + 0{,}6 \times (1 ;\ -1)$.
- Donc $\pi_n = \pi + 0{,}6 \times 0{,}5^n \times (1 ;\ -1)$ : c'est le $u_n - 0{,}4 = 0{,}6 \times 0{,}5^n$ de la notion 7.

**L'échelle logarithmique.** Si l'écart vaut $e_n \approx C \, |\lambda_2|^n$, alors $\log e_n \approx \log C + n \log |\lambda_2|$ : une **droite** en fonction de $n$. Sur un graphique à axe vertical logarithmique, on voit une droite, dont la pente donne $|\lambda_2|$. Pour la chaîne à 2 états, $\log_{10} 0{,}5 \approx -0{,}30$ : une décimale de gagnée tous les 3,3 pas.

**Dans le projet.** Pour diviser l'écart par 10, il faut $\frac{\ln 10}{-\ln |\lambda_2|}$ pas.

| Matrice | $\lvert\lambda_2\rvert$ | Écart divisé par 2 | Écart divisé par 10 |
|---|:-:|:-:|:-:|
| chaîne à 2 états | 0,5 | 1 pas | 3,3 pas |
| dés seuls $D$ (par lancer) | 0,930 | 9,6 lancers | 32 lancers |
| modèle complet $Q_4$ (par tour, prison courte) | 0,751 | 2,4 tours | 8 tours |

Avec toutes les règles, c'est bien plus rapide, même en tenant compte des 1,19 lancer par tour ($0{,}930^{1{,}19} \approx 0{,}92$ par tour pour les dés seuls). La prison et les cartes « remettent le pion à zéro » : il repart souvent de la case 10 ou de la case 0.

**Le prof peut demander.**

- *« Pourquoi la puissance itérée converge-t-elle ? »* Par le théorème (chaîne irréductible et apériodique). La vitesse vient de $|\lambda_2| < 1$.
- *« Pourquoi une droite en échelle logarithmique ? »* L'écart se comporte comme $C \, |\lambda_2|^n$, donc son logarithme est affine en $n$.

---

## 12. Le calcul modulo

**L'idée.** $a \bmod m$ est le reste de la division euclidienne de $a$ par $m$. Le plateau est un cercle : après la case 39 vient la case 0, donc la nouvelle case vaut $(\text{case} + \text{dés}) \bmod 40$. En Python, c'est `%`.

**Exemples.** De la case 35, on fait 9 : $35 + 9 = 44 = 1 \times 40 + 4$, on arrive en case 4 (Impôts sur le revenu). En 30 lancers, on avance d'environ $30 \times 7 = 210 = 5 \times 40 + 10$ cases : 5 tours de plateau, et on est vers la case 10.

**L'astuce du modulo 20.** On regarde la position **modulo 20** : on ne distingue plus la case $j$ de la case $j + 20$, qui lui fait face. « Allez en prison » envoie 30 sur 10, deux cases de même reste modulo 20. Vue modulo 20, la règle ne fait donc rien : le pion avance avec les dés sur un plateau de 20 cases. La matrice de ce petit plateau est bistochastique, et le critère est vérifié avec $n = 2$ (en 2 lancers, on avance de 4 à 24 cases : 21 valeurs). Chaque reste a la probabilité $\frac{1}{20}$ :

$$\pi(j) + \pi(j + 20) = \frac{1}{20} \qquad \text{pour } j = 0, \dots, 19$$

Pour $j = 10$, comme $\pi(30) = 0$ : $\pi(10) = \frac{1}{20} = 5\,\%$ **exactement**.

**La même astuce sur le mini-plateau avec prison**, modulo 2. La prison envoie 3 sur 1, deux cases impaires : modulo 2, elle ne fait rien. À chaque coup, la parité change (pile) ou non (face), une fois sur deux : à long terme, chaque parité a la probabilité $\frac{1}{2}$. Donc $\pi(1) + \pi(3) = \frac{1}{2}$, et comme $\pi(3) = 0$, $\pi(1) = \frac{1}{2}$. Le calcul direct donne bien $\pi = \left(\frac{1}{6}, \frac{1}{2}, \frac{1}{3}, 0\right)$.

**Dans le projet.** La construction de $D$ avec `(i + s) % 40`, les 5 % exacts de la version 2, et la compensation des cases face à face : les cases 16 à 19 (l'orange et la Caisse de communauté 17) dépassent 2,5 % d'autant que les cases d'en face, 36 à 39, sont en dessous.

**Le prof peut demander.** *« Et avec les cartes ? »* L'astuce ne marche plus : la carte « Départ » envoie la case 7 sur la case 0, qui n'ont pas le même reste. Dans la version 3, $\pi(10) + \pi(30) \approx 5{,}9\,\%$.

---

## 13. Distance entre deux lois

**L'idée.** Pour mesurer si $\pi_n$ est encore loin de la loi stationnaire, on utilise

$$d(a, b) = \frac{1}{2} \sum_j |a_j - b_j|$$

C'est la **part de probabilité « mal placée »**, celle qu'il faut déplacer pour passer d'une loi à l'autre. Elle vaut entre 0 (lois identiques) et 1 (aucune case en commun). Le $\frac{1}{2}$ évite de compter deux fois chaque morceau mal placé : là où il y en a trop, et là où il en manque.

**Exemple : le mini-plateau après 2 coups.** $\pi_2 = \left(\frac{1}{4}, 0, \frac{1}{4}, \frac{1}{2}\right)$ et la loi uniforme ont pour écarts $0, \frac{1}{4}, 0, \frac{1}{4}$, de somme $\frac{1}{2}$, donc $d = \frac{1}{4}$ : il suffit de déplacer $\frac{1}{4}$ de probabilité de la case 3 vers la case 1. Toute la suite : $d_0 = \frac{3}{4}$, $d_1 = \frac{1}{2}$, $d_2 = \frac{1}{4}$, $d_3 = \frac{1}{4}$, $d_4 = \frac{1}{8}$, $d_5 = \frac{1}{8}$, $d_6 = \frac{1}{16}$ : l'écart est divisé par 2 tous les 2 pas, soit environ $\times 0{,}707$ par pas, le $|\lambda_2|$ du mini-plateau. Pour la chaîne à 2 états, $d_n = 0{,}6 \times 0{,}5^n$.

**Dans le projet.** Dés seuls : après 30 lancers, $d \approx 0{,}07$, et il faut 58 lancers pour passer sous 1 %. Modèle complet (prison courte) : $d$ passe sous 1 % au bout de 15 tours. Le pion « oublie » la case Départ en une quinzaine de tours, sur les 140 d'une partie.

**Le prof peut demander.** *« Que veut dire $d = 0{,}05$ ? »* 5 % de la probabilité n'est pas au même endroit qu'à long terme.

---

## 14. Simulation de Monte-Carlo et nombre de parties à simuler

**L'idée.**

- **Monte-Carlo** : faire jouer l'ordinateur au hasard un grand nombre de fois, et compter.
- **Loi des grands nombres** : la fréquence d'un événement se rapproche de sa probabilité quand le nombre d'essais $N$ grandit.
- **Bernoulli** : $X = 1$ si l'événement arrive (probabilité $p$), 0 sinon. $E[X] = p$ et $V(X) = p(1 - p)$ (comme $X^2 = X$, $E[X^2] = p$).
- La fréquence $F_N$ est la moyenne de $N$ variables de Bernoulli **indépendantes** : $E[F_N] = p$ et $V(F_N) = \frac{p(1 - p)}{N}$.
- **Bienaymé-Tchebychev** : $P\big(|X - E[X]| \ge \varepsilon\big) \le \frac{V(X)}{\varepsilon^2}$, donc $P\big(|F_N - p| \ge \varepsilon\big) \le \frac{p(1 - p)}{N \varepsilon^2}$.

**Exemple à la main : estimer $P(\text{double}) = \frac{1}{6}$** avec $N = 3\,600$ lancers. $V(F_N) = \frac{5/36}{3600} \approx 0{,}0000386$ (écart-type ≈ 0,0062). Avec $\varepsilon = 0{,}02$ :

$$P\Big(\big|F_N - \tfrac{1}{6}\big| \ge 0{,}02\Big) \le \frac{5/36}{3600 \times 0{,}02^2} = \frac{5/36}{1{,}44} \approx 0{,}096$$

Moins de 10 % de risque de se tromper de plus de 2 points. Une simulation de 3 600 lancers a par exemple donné 0,169, pour 0,167 attendu.

**Dans le projet : combien de parties ?** On veut les 40 écarts inférieurs à $\varepsilon$ en même temps, avec un risque au plus $\alpha$.

1. Pour une case : $P\big(|F_N(j) - p_j| \ge \varepsilon\big) \le \frac{p_j (1 - p_j)}{N \varepsilon^2} \le \frac{p_j}{N \varepsilon^2}$, car $1 - p_j \le 1$.
2. Pour « au moins une case » : la probabilité que l'un des événements arrive est au plus la somme des probabilités ($P(A \text{ ou } B) \le P(A) + P(B)$), et $\sum_j p_j = 1$ :

$$P(\text{au moins un écart} \ge \varepsilon) \le \sum_{j=0}^{39} \frac{p_j}{N \varepsilon^2} = \frac{1}{N \varepsilon^2}$$

3. Il suffit que $N \ge \frac{1}{\alpha \varepsilon^2}$. Avec $\varepsilon = 0{,}005$ et $\alpha = 0{,}05$ : $N = \frac{1}{0{,}05 \times 0{,}005^2} = 800\,000$ parties.

On simule des **parties séparées**, pas un seul pion très longtemps, car la formule $\frac{p(1 - p)}{N}$ demande l'indépendance, et les positions successives d'un même pion dépendent les unes des autres. L'écart observé est bien plus petit que $\varepsilon$ : l'inégalité de Bienaymé-Tchebychev marche pour toute loi, donc elle est très prudente. L'écart typique, $\sqrt{p(1 - p)/N}$, ne vaut qu'environ 0,00017 pour $p = 2{,}5\,\%$.

**Ce que la simulation vérifie, ou pas.**

- Elle **vérifie** que les matrices traduisent bien les règles : le simulateur joue les règles directement, sans matrice.
- Elle **ne vérifie pas** les hypothèses, qu'elle reprend (cartes avec remise, stratégie de prison, notre lecture des règles). Une règle mal comprise serait fausse des deux côtés. Pour tester une hypothèse, il faut changer la simulation, par exemple en jouant avec de vrais paquets de cartes.
- Elle ne peut pas départager deux cases dont les probabilités diffèrent de moins de $\varepsilon$ : le classement vient des calculs exacts.

**Le prof peut demander.** *« Votre simulation prouve-t-elle que le modèle est juste ? »* Elle prouve que les matrices et le simulateur décrivent le même jeu, pas que les hypothèses sont réalistes.

---

## 15. Loyer moyen, temps de rentabilité et gain marginal

**L'idée.**

- Chaque arrêt d'un adversaire sur la case $j$ rapporte le loyer $L_j$, et il s'y arrête en moyenne $f_j$ fois par tour. Par **linéarité de l'espérance** : $\text{loyer moyen par tour} = \sum_j f_j \, L_j$. Attention, $f_j$ n'est pas une probabilité : la somme des $f_j$ vaut environ 1,19 (le nombre de lancers par tour).
- **Temps de rentabilité** = coût ÷ loyer moyen par tour : le nombre de tours d'un adversaire pour être remboursé.
- **Gain marginal** d'une construction = loyer gagné en plus par tour ÷ prix de la construction : ce que rapporte chaque euro supplémentaire.

**Exemple à la main : l'orange avec des hôtels** ($f_j$ du modèle complet, prison courte, long terme).

| Case | $f_j$ (arrêts par tour) | Loyer avec hôtel | $f_j \times L_j$ |
|---|:-:|:-:|:-:|
| 16, Avenue Mozart | 0,03314 | 950 € | 31,48 € |
| 18, Boulevard Saint-Michel | 0,03482 | 950 € | 33,08 € |
| 19, Place Pigalle | 0,03629 | 1 000 € | 36,29 € |
| **Total** | | | **100,85 € par tour** |

Coût : les terrains (180 + 180 + 200 = 560 €), plus 5 constructions à 100 € (4 maisons puis l'hôtel) sur 3 cases (1 500 €), soit 2 060 €. Temps $= \frac{2\,060}{100{,}85} \approx 20{,}4$ tours d'un adversaire, soit environ 6,8 tours de jeu avec 3 adversaires (chacun joue une fois par tour).

**Exemple à la main : la 3e maison.** Sur l'Avenue Mozart, le loyer passe de 200 € à 550 € avec la 3e maison (× 2,75), pour le même prix de maison. Sur les 3 cases orange, cette 3e maison coûte $3 \times 100 = 300$ € et ajoute 350, 350 et 380 € de loyer :

$$0{,}03314 \times 350 + 0{,}03482 \times 350 + 0{,}03629 \times 380 = 11{,}60 + 12{,}19 + 13{,}79 = 37{,}58 \text{ euros par tour}$$

Soit $\frac{37{,}58}{300} \approx 0{,}125$ € par tour et par euro : **12,5 centimes**, contre 1,5 pour la 1re maison (le loyer passe de 28 €, terrain nu doublé, à 70 €), 4,6 pour la 2e, et 6,95 pour la 4e comme pour l'hôtel.

**Dans le projet.** L'orange est remboursé le plus vite (20,4 tours avec hôtels), devant le bleu ciel (22,8). La 3e maison est la plus rentable par euro pour tous les groupes sauf le marron, dont les loyers montent encore fort après (Rue Lecourbe : 180, 320 puis 450 €, pour une maison à 50 €).

**Le prof peut demander.**

- *« Pourquoi additionner les loyers moyens ? »* Linéarité de l'espérance, valable même si les arrêts ne sont pas indépendants.
- *« Qu'est-ce que ce calcul oublie ? »* L'argent disponible pour construire, le temps restant dans la partie, les échanges, et le début de partie, où la loi n'est pas encore stationnaire.

---

## Glossaire

| Mot | En clair |
|---|---|
| Variable aléatoire | un nombre qui dépend du hasard (somme des dés, case du pion) |
| Loi | les valeurs possibles et leurs probabilités |
| Espérance | la moyenne à long terme, $\sum x \, P(X = x)$ |
| Linéarité | $E[X + Y] = E[X] + E[Y]$, même sans indépendance |
| Indépendance | savoir l'un ne change rien pour l'autre : on multiplie |
| Probabilités totales | on découpe en cas, puis moyenne pondérée des cas |
| Chaîne de Markov | le prochain état ne dépend que de l'état actuel |
| État | ce qu'il faut connaître pour prévoir la suite |
| Matrice de transition | le tableau des $P_{ij}$, probabilité d'aller de $i$ à $j$ |
| Stochastique | coefficients positifs ou nuls, lignes de somme 1 |
| Bistochastique | lignes et colonnes de somme 1 : l'uniforme est stationnaire |
| Loi stationnaire | loi qui ne bouge plus : $\pi P = \pi$ |
| Irréductible | on peut aller de partout à partout |
| Apériodique | pas de rythme forcé (période 1) |
| Puissance itérée | multiplier le vecteur par $P$ jusqu'à ce qu'il ne bouge plus |
| Valeur propre | nombre $\lambda$ tel que $xP = \lambda x$ pour un $x$ non nul |
| $\lvert\lambda_2\rvert$ | le facteur qui multiplie l'écart à $\pi$ à chaque pas, environ |
| Modulo | le reste de la division : le plateau est un cercle |
| Distance $d$ | la part de probabilité mal placée, entre 0 et 1 |
| Monte-Carlo | simuler un grand nombre de fois et compter |
| Bienaymé-Tchebychev | borne le risque d'un grand écart par $V / \varepsilon^2$ |
| Arrêt | la case où finit un lancer : c'est là qu'on paie |
| Temps de rentabilité | coût ÷ loyer moyen par tour |
| Gain marginal | loyer en plus par euro, pour une construction de plus |

---

## Fiche de survie pour l'oral

1. Le pion est une chaîne de Markov : la suite ne dépend que de la case actuelle. Avec les doubles, on le regarde au début de chaque tour.
2. $P_{ij}$ = probabilité d'aller de $i$ à $j$, lignes de somme 1, et $\pi_n = \pi_0 P^n$, comme $u_n = u_0 \, q^n$.
3. Dés seuls : $D$ est bistochastique, $(uD)_j = \frac{1}{40} \times (\text{somme de la colonne } j) = \frac{1}{40}$, donc 2,5 % partout.
4. Ce sont les règles qui créent les écarts : la prison vaut 5 % exactement (modulo 20), et l'orange est atteint 14 fois sur 36 en sortant de prison.
5. Unicité et convergence : théorème admis, hypothèses vérifiées par $P^n > 0$ (par exemple $D^4 > 0$).
6. Puissance itérée : l'écart est multiplié par environ $|\lambda_2|$ à chaque pas (0,930 par lancer avec les dés seuls, 0,751 par tour avec toutes les règles).
7. Simulation : $N \ge \frac{1}{\alpha \varepsilon^2} = 800\,000$ parties. Elle valide les matrices, pas les hypothèses (les cartes sont tirées avec remise des deux côtés).
8. Rentabilité : loyer moyen $= \sum f_j L_j$, temps = coût ÷ loyer moyen. Orange en 20 tours d'un adversaire, 3e maison la plus rentable par euro.
9. Unités : 1 tour ≈ 1,19 lancer ($\frac{43}{36}$ sans la prison) ; une partie ≈ 140 tours de jeu (25 à 30 tours de plateau).
10. Si tu bloques : dis ce qui est admis, ce qui est une hypothèse, et comment on l'a vérifié.
