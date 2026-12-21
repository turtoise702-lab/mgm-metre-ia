# Le langage des commandes de MGM METRE

Une commande par ligne. Le même langage sert au branchement direct (outil `executer`), à la
ligne de commande et au fichier d'échange. Les colonnes de chaque module sont dans
[`colonnes.md`](colonnes.md).

## Lire le projet

Avec le branchement direct ou la ligne de commande seulement. Commence toujours par
`Lire le projet` : les bâtiments, leurs niveaux, catalogues, modules et valeurs par défaut.

- `Lire le module Poteaux [de "Villa"] [au niveau "RDC"] [en détail]` — les lignes, dans la forme où elles s'écrivent
- `Lire les résultats du module Poteaux` / `du bâtiment "Villa"` / `de l'écran Synthèse` / `du projet`
- `Lire la note de la ligne P1 du module Poteaux` / `du module …` / `de l'écran Terrassement` / `du bâtiment …` / `du projet` — les étapes du calcul

Une lecture trop longue est coupée : resserre-la (un module, un niveau, une ligne).

Réutilise les noms déjà présents dans le projet (bâtiments, niveaux, revêtements, types
d'agglos) au lieu d'en inventer de voisins.

## La forme des commandes

Tout se désigne par son nom, comme à l'écran : un bâtiment entre guillemets, un module par son nom,
une ligne par son repère. « de "Villa" » vise le bâtiment Villa ; sans lui, c'est le bâtiment
ouvert à l'écran. Les nombres s'écrivent **toujours avec un point** (0.25, jamais 0,25), puisque la virgule sépare les
colonnes ; les longueurs sont en
mètres, les diamètres en millimètres. Une ligne qui commence par # est un commentaire.

**Créer**
- `Créer bâtiment "Annexe"`
- `Créer niveau "R+1" dans "Villa"`
- `Ajouter le module : Poteaux` (ou `Dans "Villa", ajouter le module : Poteaux`)
- `Créer revêtement "Carrelage 40x40" (Sol)` — le type est Sol, Mur ou Plafond

**Écrire des lignes** — un en-tête, puis une ligne par élément, `colonne = valeur` séparées par des virgules :
```
Ajouter au module Poteaux de "Villa" :
  - P1 : type = Rect., a = 0.25, b = 0.25, hauteur libre = 3, nombre = 4, niveau = RDC
Modifier le module Poteaux :
  - P1 : nombre = 6
```
Donne à chaque ligne un repère unique dans son tableau (P1, P2, PT3…). Un module à plusieurs
tableaux nomme le tableau entre parenthèses : `Ajouter au module Maçonnerie & Chaînages (Ouvertures) :`.
`Modifier` ne change que les colonnes écrites. Une valeur que tu n'as pas lue reste vide
(`colonne =`) et entre dans la liste « À vérifier ».

**Le ferraillage longitudinal** s'écrit par blocs numérotés à partir de 1 : `bloc 1 diamètre = 12,
bloc 1 nombre = 4, bloc 1 longueur = 3.5`. Les modules qui comptent les recouvrements écrivent
`bloc 1 coefficient = 40` au lieu de la longueur. La fosse a deux familles : `poteau bloc 1 …` et
`chaînage bloc 1 …`. Un bloc qui manque est ajouté.

**Supprimer**
- `Supprimer les lignes P2, P3 du module Poteaux`
- `Supprimer le module Poteaux de "Villa"`, `Supprimer le niveau "R+1"`, `Supprimer le bâtiment "Annexe"`
- `Supprimer le revêtement "Crépi"`, `Supprimer du barème des agglos : "Agglo 10"`
- `Confirmer les suppressions` : l'utilisateur confirme d'avance les suppressions de cet envoi, et
  MGM METRE ne lui pose pas la question. Sans elle, MGM METRE la pose à l'écran avant d'écrire ;
  s'il refuse, rien de l'envoi n'est écrit.

**Régler**
- `Régler le module Poteaux : dosage béton armé = 350, coffrage = non, nombre de blocs = 2`
- `Régler l'écran Terrassement : …`, `Régler l'écran Revêtements : …`, `Régler le projet : maître d'ouvrage = …`
- `Régler longueur_barre_commerciale = 12` (une valeur par défaut du bâtiment)

**Les catalogues et les barèmes** — un en-tête, puis une entrée par ligne, son nom entre guillemets :
```
Ajouter aux niveaux de "Villa" :
  - "R+1" : code = R1
Modifier le barème des agglos :
  - "Agglo 15" : épaisseur = 0.15
```
Pour renommer une entrée : `nom = <nouveau nom>`.

**Les autres gestes**
- `Dupliquer la ligne P1 du module Poteaux en P1bis`
- `Copier de "Villa" vers "Annexe" : niveaux, revêtements, barème des agglos, barème des fosses, terrassement, modules, valeurs par défaut` (la façon de travailler, jamais les lignes de métré)
- `Renommer le bâtiment "Villa" en "Villa R+1"`, `Modifier le bâtiment "Villa" : code = V1`
- `Ouvrir le bâtiment "Annexe"` (les commandes sans « de "…" » le visent ensuite)
- `Enregistrer`

**Les fichiers** — écrits dans le dossier du fichier du projet ; donne le nom seul, sans dossier.
Un fichier qui existe déjà n'est pas remplacé : l'envoi est refusé, choisis un autre nom.
- `Exporter en Excel "Devis Villa.xlsx"` — le bordereau
- `Enregistrer la note du module Poteaux dans "Note poteaux.docx"` (la portée s'écrit comme pour
  `Lire la note` ; un nom en `.txt` donne la note en texte)
- `Enregistrer sous "Villa v2.mtr"` (le projet continue dans ce fichier)
- `Ouvrir le projet "Annexe.mtr"` : un autre projet du même dossier, toujours en dernière
  commande. Si le projet ouvert a des modifications, écris `Enregistrer` avant, seulement si
  l'utilisateur te l'a demandé ; sinon l'envoi est refusé.

**À la fin**, la liste de ce que tu n'as pas pu lire :
```
À vérifier :
  - La hauteur de P2 n'est pas cotée sur le plan R+1.
```

## Exemple de fichier

```
Créer bâtiment "Villa"
Créer niveau "RDC" dans "Villa"
Créer revêtement "Enduit ciment" (Mur) dans "Villa"
Dans "Villa", ajouter le module : Poteaux
Ajouter au module Poteaux de "Villa" :
  - P1 : type = Rect., a = 0.25, b = 0.25, hauteur libre = 3, nombre = 4, niveau = RDC, bloc 1 diamètre = 12, bloc 1 nombre = 4, bloc 1 longueur = 3.5
  - P2 : type = Rect., a = 0.20, b = 0.30, hauteur libre =, nombre = 2, niveau = RDC
Régler le module Poteaux de "Villa" : dosage béton armé = 350
À vérifier :
  - La hauteur de P2 n'est pas cotée sur le plan.
```

## La réponse de MGM METRE

Elle rend les lectures demandées, le nombre de commandes qui ont changé le projet, les fichiers
écrits, et la liste « À vérifier ». Une commande fautive n'écrit rien de l'envoi : la réponse
nomme la ligne et la faute. Corrige-la et renvoie tout l'envoi.
