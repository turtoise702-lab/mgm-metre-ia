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

- `Lire le devis [de "Villa"]` — les lignes du devis avec leurs prix et leurs montants, les totaux du projet, et ce qui manque
- `Lire les lignes sans prix du devis [de "Villa"]` — seulement ce qu'il reste à chiffrer
- `Lire les lignes habituelles du module Plomberie sanitaire` — la liste de l'utilisateur pour ce module de saisie
- `Lire les bibliothèques` ; `Lire la bibliothèque "Lomé 2027"` — les bibliothèques de prix de l'ordinateur
- `Lire la bibliothèque "Lomé 2027" pour le devis [de "Villa"]` — ce qu'elle changerait au devis, sans rien écrire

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
`Modifier` ne change que les colonnes écrites. Une valeur laissée de côté avec l'utilisateur
s'écrit vide (`colonne =`).

**Les modules de saisie** (travaux préparatoires, toiture, électricité, climatisation, sécurité
incendie, plomberie, autres travaux) n'ont pas de repère : la ligne se désigne par sa
désignation, entre guillemets. L'unité est obligatoire à l'ajout.
```
Ajouter au module Plomberie sanitaire de "Villa" :
  - "Lavabo simple complet avec robinetterie" : unité = U, quantité = 3, niveau = RDC
  - "Lavabo simple complet avec robinetterie" : unité = U, quantité = 2, niveau = R+1
Modifier le module Plomberie sanitaire de "Villa" :
  - "Lavabo simple complet avec robinetterie" : niveau = R+1, quantité = 4
```
Quand la même désignation revient à plusieurs niveaux, `niveau` dit laquelle modifier. Pour
déplacer ou renommer une ligne : `nouveau niveau = …`, `nouvelle désignation = …`. Pour en
supprimer une : `Supprimer les lignes "Lavabo…" du module Plomberie sanitaire au niveau "RDC"`.

**Le ferraillage longitudinal** s'écrit par blocs numérotés à partir de 1 : `bloc 1 diamètre = 12,
bloc 1 nombre = 4, bloc 1 longueur = 3.5`. Les modules qui comptent les recouvrements écrivent
`bloc 1 coefficient = 40` au lieu de la longueur. La fosse a deux familles : `poteau bloc 1 …` et
`chaînage bloc 1 …`. Un bloc qui manque est ajouté.

**Les revêtements** s'écrivent par couches numérotées à partir de 1, face par face. Sur un mur ou
un voile, chaque couche a ses deux hauteurs depuis le bas, et **« à » est toujours à écrire** :
sans elle, la couche compte zéro. Un mur de 3 m enduit, puis carrelé jusqu'à 2 m et peint
au-dessus : `face 1 couche 1 = Enduit ciment, face 1 couche 1 de = 0, face 1 couche 1 à = 3,
face 1 couche 2 = Carrelage, face 1 couche 2 de = 0, face 1 couche 2 à = 2, face 1 couche 3 =
Peinture, face 1 couche 3 de = 2, face 1 couche 3 à = 3`. Sur une dalle, un sol, un escalier ou une
fosse, une couche couvre toute la face et n'a pas de hauteur : `face inférieure couche 1 = Enduit
ciment, face inférieure couche 2 = Peinture`. Une couche qui manque est ajoutée. Le nombre de
couches se règle aussi : `Régler le module Voiles : nombre de couches face 1 = 3`.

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
- `Copier de "Villa" vers "Annexe" : niveaux, revêtements, barème des agglos, barème des fosses, terrassement, modules, valeurs par défaut, prix du devis` (la façon de travailler, jamais les lignes de métré ; les prix remplissent les cases vides des lignes identiques)
- `Renommer le bâtiment "Villa" en "Villa R+1"`, `Modifier le bâtiment "Villa" : code = V1`
- `Ouvrir le bâtiment "Annexe"` (les commandes sans « de "…" » le visent ensuite)
- `Enregistrer`

**Les prix du devis** — un en-tête, puis une ligne par prix, la désignation du devis entre guillemets :
```
Ajouter les prix du devis de "Villa" :
  - "Lavabo simple complet avec robinetterie" : prix = 45000, origine = devis de mars 2026
  - "Béton armé pour Poteaux" : niveau = R+1, prix = 160000, origine = donné par l'utilisateur
```
- Le prix est le prix unitaire hors taxes. `origine` est obligatoire : elle s'affiche dans
  l'écran Devis.
- Sans `niveau`, le prix vaut pour cette ligne à tous les niveaux.
- Si deux lots ou deux unités portent la même désignation, ajoute `lot = …` ou `unité = …`.
- `Ajouter` refuse une ligne qui a déjà un autre prix. `Modifier les prix du devis :` le
  remplace ; `prix =` laissé vide l'efface.

**Les bibliothèques de prix** — l'utilisateur les crée dans MGM METRE (*Bibliothèques de prix…*) :
- `Appliquer la bibliothèque "Lomé 2027" [au devis de "Villa"]` : remplit les cases vides.
  Ajoute `en remplaçant les prix` pour changer aussi les prix différents.
- `Enregistrer les prix du devis [de "Villa"] dans la bibliothèque "Lomé 2027"` : ajoute ceux
  qui lui manquent. Ajoute `en remplaçant les prix` pour changer aussi les siens. *Annuler* ne
  défait pas cette écriture : la bibliothèque est hors du projet.

**L'en-tête du devis** se remplit par `Régler le projet : …` : nom projet, maitre ouvrage, lieu
travaux, date etablissement (2026-12-24), variante devis, note entete devis, tva devis, note
total devis.

**Les fichiers** — écrits dans le dossier du fichier du projet ; donne le nom seul, sans dossier.
Un fichier qui existe déjà n'est pas remplacé : l'envoi est refusé, choisis un autre nom.
- `Exporter en Excel "Bordereau Villa.xlsx"` — le bordereau des matériaux
- `Exporter le devis en Excel "Devis Villa.xlsx"` — le devis quantitatif et estimatif
- `Enregistrer la note du module Poteaux dans "Note poteaux.docx"` (la portée s'écrit comme pour
  `Lire la note` ; un nom en `.txt` donne la note en texte)
- `Enregistrer sous "Villa v2.mtr"` (le projet continue dans ce fichier)
- `Ouvrir le projet "Annexe.mtr"` : un autre projet du même dossier, toujours en dernière
  commande. Si le projet ouvert a des modifications, écris `Enregistrer` avant, seulement si
  l'utilisateur te l'a demandé ; sinon l'envoi est refusé.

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
```

## La réponse de MGM METRE

Elle rend les lectures demandées, ce qu'une bibliothèque de prix a écrit ou laissé de côté, le nombre de commandes qui ont changé le projet et les
fichiers écrits. Une commande fautive n'écrit rien de l'envoi : la réponse nomme la ligne et la
faute. Corrige-la et renvoie tout l'envoi.
