> **Statut : ce qui reste à faire, et seulement cela,** pour le moteur.
> Ce qui est fait en sort et devient une entrée de `CHANGELOG.md`, qui
> renvoie au document expliquant le détail. Un point devenu trop lourd
> ouvre un plan daté dans `dev/plans/`.

# Feuille de route de stase (mise à jour 2026-12-14)

## La vitesse du moteur (audit du 2026-12-14)

Mesurée sur les chaînes réelles de card, la lenteur ne vient pas de
l'agrégation mais du code Python qui l'entoure, et Rust est écarté.
Les mesures, les lignes en cause et chaque piste sont dans
`dev/audits/2026-12-14_speed.md`, dont les identifiants (V1, R3…) sont
repris ici. Le travail se fait sur une branche dans un worktree, et
revient dans `main` quand goldens et empreintes de card sont verts
(`dev/decisions.md`).

- un banc rejouable sur le générateur synthétique de l'audit, à la place
  de `benchmarks/bench_rrse.py` dont les données n'existent plus (R7),
  avant tout le reste
- le fan-out `keep: all` vectorisé (V1), avec les unités de date (V6) et
  le couplage à connaître (R5)
- la grille des pas non journaliers par arithmétique de dates (V2)
- la fenêtre adaptative sans préparation refaite (V3)
- le repli mort de `_groupby_agg` (R3)
- écrire à card le message sur le filtre de Lyne et Hollick et la
  conversion en tableau (C1, C2), mesures à l'appui, avec la
  vérification des valeurs littérales qui seraient aussi des noms de
  colonnes (R6)
- selon le besoin, quand les séries se compteront en milliers : les
  boucles par série (V4), l'appel des fonctions groupe par groupe (V5)
- en passant : `expand` et les noms qui se prolongent (R4), le test LTP
  de 22 s (D5)

Trois questions sont à creuser avec Lou, une par une, avant d'y toucher
(Lou, 2026-12-14) :

- ce que reçoivent les fonctions des fiches, Series ou tableaux numpy
  (D2), qui ne se pose que si V5 domine encore après V1 à V4
- la marque des colonnes creuses, aujourd'hui dans `DataFrame.attrs`,
  qui se perd en silence (D3) : à régler avant que card ne reparte de
  tables intermédiaires ("Repartir d'une variable intermédiaire", dans
  sa feuille de route)
- les séries mensuelles datées en fin de mois, hors de leur grille
  (D4), à trancher avant de toucher à la grille (V2)

## `sampling_period` par série via dictionnaire

Fonctionnalité listée à l'époque de la conversion, jamais faite parce
que `Adaptive` couvre le besoin autrement. À reprendre seulement si un
usage réel apparaît côté card, pas par symétrie d'API.
