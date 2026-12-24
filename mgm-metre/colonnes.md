# Les colonnes de MGM METRE

Écrit par MGM METRE 1.2.0 lui-même, depuis la table des colonnes qu'il accepte. Ne pas modifier à la main.

## Les modules et leurs colonnes

### Semelles isolées
- `type` : Rect. ou Tronc P. — Rect. | Tronc P.
- `a1` : petite base a1, Tronc P. seulement (m)
- `b1` : petite base b1, Tronc P. seulement (m)
- `a2` : côté a2 de la base (m)
- `b2` : côté b2 de la base (m)
- `hauteur` : hauteur du talon h (m)
- `h'` : hauteur de la pyramide h', Tronc P. seulement (m)
- `profondeur` : profondeur de la fouille (m)
- `épaisseur propreté` : épaisseur du béton de propreté (m)
- `débord` : débord de la fouille (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, coffré (oui ou non), dosage beton arme, dosage beton proprete, longueur barre commerciale, ratio gravier, ratio gravier bp, ratio sable, ratio sable bp

### Semelles filantes
- `longueur` : longueur (m)
- `largeur patin` : largeur du patin B (m)
- `hauteur semelle` : hauteur du patin (m)
- `largeur longrine` : largeur de la longrine b (m)
- `hauteur longrine` : hauteur de la longrine (m)
- `profondeur` : profondeur de la fouille (m)
- `épaisseur propreté` : épaisseur du béton de propreté (m)
- `débord` : débord de la fouille (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, coffré (oui ou non), dosage beton arme, dosage beton proprete, longueur barre commerciale, ratio gravier, ratio gravier bp, ratio sable, ratio sable bp

### Dallage au sol
- `longueur` : longueur (m)
- `largeur` : largeur (m)
- `épaisseur` : épaisseur (m)
- `revêtement` : revêtement de sol — nom d'un revêtement du bâtiment
- `diamètre sens b` : quadrillage, barres parallèles à b (entier, mm)
- `espacement sens b` : quadrillage, espacement sens b (m)
- `diamètre sens l` : quadrillage, barres parallèles à L (entier, mm)
- `espacement sens l` : quadrillage, espacement sens L (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, coffré (oui ou non), dosage beton dallage, longueur barre commerciale, ratio gravier, ratio sable

### Dalles pleines
- `longueur` : longueur (m)
- `largeur` : largeur (m)
- `épaisseur` : épaisseur (m)
- `revêtement supérieur` : revêtement du dessus — nom d'un revêtement du bâtiment
- `revêtement inférieur` : revêtement du dessous — nom d'un revêtement du bâtiment
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, dosage beton arme, longueur barre commerciale, ratio gravier, ratio sable

### Voiles
- `longueur` : longueur (m)
- `hauteur` : hauteur (m)
- `épaisseur` : épaisseur (m)
- `revêtement extérieur 1` : 1re couche, face extérieure — nom d'un revêtement du bâtiment
- `hauteur revêtement extérieur 1` : hauteur de la 1re couche extérieure (m)
- `revêtement extérieur 2` : 2e couche, face extérieure — nom d'un revêtement du bâtiment
- `revêtement intérieur 1` : 1re couche, face intérieure — nom d'un revêtement du bâtiment
- `hauteur revêtement intérieur 1` : hauteur de la 1re couche intérieure (m)
- `revêtement intérieur 2` : 2e couche, face intérieure — nom d'un revêtement du bâtiment
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, dosage beton arme, longueur barre commerciale, ratio gravier, ratio sable

### Dalles à corps creux
- `longueur nervure` : longueur des nervures, sens porteur (m)
- `longueur perpendiculaire` : longueur perpendiculaire aux nervures (m)
- `entraxe` : entraxe des nervures (m)
- `hauteur nervure` : hauteur de la nervure (m)
- `largeur nervure` : largeur de la nervure (m)
- `épaisseur table` : épaisseur de la table de compression (m)
- `diamètre cadre` : cadres des nervures (entier, mm)
- `espacement cadres` : espacement des cadres (m)
- `longueur cadre` : longueur développée d'un cadre (m)
- `diamètre table sens h` : treillis de la table, sens h (entier, mm)
- `espacement table sens h` : treillis de la table, espacement sens h (m)
- `diamètre table sens l` : treillis de la table, sens L (entier, mm)
- `espacement table sens l` : treillis de la table, espacement sens L (m)
- `revêtement supérieur` : revêtement du dessus — nom d'un revêtement du bâtiment
- `revêtement inférieur` : revêtement du dessous — nom d'un revêtement du bâtiment
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N coefficient` (recouvrement, en nombre de diamètres)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte cadre, coefficient perte coffrage, coefficient perte hourdis, dosage beton arme, hourdis par kg ciment, longueur barre commerciale, nervures prefabriquees (oui ou non), ratio gravier, ratio sable, rendement hourdis, volume sable par kg ciment hourdis

### Fosses septiques & puisards
Tableau (Fosses) :
- `nb usagers` : libellé d'une ligne du barème des fosses
- `nombre` : nombre d'ouvrages identiques (entier)
- `l comp1` : longueur du compartiment 1 (m)
- `l comp2` : longueur du compartiment 2 (m)
- `l épuration` : longueur de l'épurateur (m)
- `largeur intérieure` : largeur intérieure (m)
- `hauteur d'eau` : hauteur d'eau (m)
- `hauteur épuration` : hauteur de l'épurateur (m)
- `épaisseur béton de propreté` : béton de propreté (m)
- `épaisseur radier` : radier (m)
- `radier bloc 1 diamètre` : radier, nappe inférieure sens 1 (entier, mm)
- `radier bloc 1 espacement` : (m)
- `radier bloc 2 diamètre` : radier, nappe inférieure sens 2 (entier, mm)
- `radier bloc 2 espacement` : (m)
- `radier bloc 3 diamètre` : radier, nappe supérieure sens 1 (entier, mm)
- `radier bloc 3 espacement` : (m)
- `radier bloc 4 diamètre` : radier, nappe supérieure sens 2 (entier, mm)
- `radier bloc 4 espacement` : (m)
- `nombre de poteaux` : poteaux d'angle et intermédiaires (entier)
- `poteau a` : section des poteaux, côté a (m)
- `poteau b` : section des poteaux, côté b (m)
- `enrobage poteau` : (m)
- `diamètre cadre poteau` :  (entier, mm)
- `espacement cadres poteau` : (m)
- `crochet cadre poteau` : (m)
- `chaînage a` : section des chaînages, côté a (m)
- `chaînage b` : section des chaînages, côté b (m)
- `nombre de chaînages` : nombre de rangs de chaînage (entier)
- `enrobage chaînage` : (m)
- `diamètre cadre chaînage` :  (entier, mm)
- `espacement cadres chaînage` : (m)
- `crochet cadre chaînage` : (m)
- `épaisseur dalle` : dalle de couverture (m)
- `dalle bloc 1 diamètre` : dalle, lit 1 sens 1 (entier, mm)
- `dalle bloc 1 espacement` : (m)
- `dalle bloc 2 diamètre` : dalle, lit 1 sens 2 (entier, mm)
- `dalle bloc 2 espacement` : (m)
- `dalle bloc 3 diamètre` : dalle, lit 2 sens 1 (entier, mm)
- `dalle bloc 3 espacement` : (m)
- `dalle bloc 4 diamètre` : dalle, lit 2 sens 2 (entier, mm)
- `dalle bloc 4 espacement` : (m)
- `type d'agglo` : nom d'un type d'agglo du barème
- `enduit intérieur` : revêtement des parois intérieures — nom d'un revêtement du bâtiment
- `enduit extérieur` : revêtement des parois extérieures — nom d'un revêtement du bâtiment
- `dn100` : tuyau DN100 (mètres linéaires)
- `dn125` : tuyau DN125 (mètres linéaires)
- `trappes` : nombre de trappes de visite (entier)
- `gravier 5/25` : épurateur (m)
- `charbon` : épurateur (m)
- `gravier fin` : épurateur (m)
- `hauteur de fouille` : (m)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `poteau bloc N diamètre` (mm), `poteau bloc N nombre`, `poteau bloc N coefficient` (recouvrement, en nombre de diamètres)
- ferraillage : `chaînage bloc N diamètre` (mm), `chaînage bloc N nombre`, `chaînage bloc N coefficient` (recouvrement, en nombre de diamètres)
Tableau (Puisards) :
- `diamètre intérieur` : (m)
- `hauteur totale` : (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `épaisseur mur` : (m)
- `type d'agglo` : nom d'un type d'agglo du barème
- `épaisseur dalle` : dalle de couverture (m)
- `dalle bloc 1 diamètre` : dalle, lit 1 sens 1 (entier, mm)
- `dalle bloc 1 espacement` : (m)
- `dalle bloc 2 diamètre` : dalle, lit 1 sens 2 (entier, mm)
- `dalle bloc 2 espacement` : (m)
- `dalle bloc 3 diamètre` : dalle, lit 2 sens 1 (entier, mm)
- `dalle bloc 3 espacement` : (m)
- `dalle bloc 4 diamètre` : dalle, lit 2 sens 2 (entier, mm)
- `dalle bloc 4 espacement` : (m)
- `dn100` : tuyau DN100 (mètres linéaires)
- `hauteur de fouille` : (m)
- `niveau` : nom d'un niveau du bâtiment
Réglages : coefficient perte acier, coefficient perte agglos, coefficient perte beton, coefficient perte cadres, coefficient perte coffrage, coefficient perte mortier, dosage beton arme, dosage beton proprete, dosage ciment mortier, epaisseur joint mortier, epaisseur mur, garde au dessus niveau eau, longueur barre commerciale, ratio gravier, ratio gravier proprete, ratio sable, ratio sable mortier, ratio sable proprete

### Maçonnerie & Chaînages
Tableau (Murs) :
- `type d'agglo` : nom d'un type d'agglo du barème
- `longueur` : longueur (m)
- `hauteur` : hauteur (m)
- `revêtement extérieur 1` : 1re couche, face extérieure — nom d'un revêtement du bâtiment
- `hauteur revêtement extérieur 1` : hauteur de la 1re couche extérieure (m)
- `revêtement extérieur 2` : 2e couche, face extérieure — nom d'un revêtement du bâtiment
- `revêtement intérieur 1` : 1re couche, face intérieure — nom d'un revêtement du bâtiment
- `hauteur revêtement intérieur 1` : hauteur de la 1re couche intérieure (m)
- `revêtement intérieur 2` : 2e couche, face intérieure — nom d'un revêtement du bâtiment
- `niveau` : nom d'un niveau du bâtiment
Tableau (Ouvertures) :
- `mur` : référence du mur qui porte l'ouverture (le niveau vient du mur)
- `type` : Porte, Fenêtre, Baie vitrée, Autre ou Ouverture libre — Porte | Fenêtre | Baie vitrée | Autre | Ouverture libre
- `matériau` : Non défini, Alu, Métallique ou Bois — Non défini | Alu | Métallique | Bois
- `largeur` : largeur (m)
- `hauteur` : hauteur (m)
- `allège` : hauteur d'allège (m)
- `remarque` : texte libre
- `nombre` : nombre d'ouvrages identiques (entier)
Tableau (Chaînages) :
- `type` : Chaînage ou Longrine — Chaînage | Longrine
- `longueur` : longueur (m)
- `a` : côté a de la section (m)
- `b` : côté b de la section (m)
- `enrobage` : enrobage (m)
- `diamètre cadre` : cadres (entier, mm)
- `espacement cadres` : espacement des cadres (m)
- `longueur crochet` : longueur d'un crochet de cadre (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N coefficient` (recouvrement, en nombre de diamètres)
Réglages : coefficient perte acier, coefficient perte agglos, coefficient perte beton, coefficient perte cadres, coefficient perte coffrage, coefficient perte mortier, dosage beton arme, dosage ciment mortier, epaisseur joint mortier, longueur barre commerciale, ratio gravier, ratio sable, ratio sable mortier

### Poutres
- `longueur` : longueur de la travée (m)
- `largeur` : largeur (m)
- `hauteur totale` : hauteur totale, dalle comprise (m)
- `épaisseur de dalle` : épaisseur de la dalle portée (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, dosage beton arme, longueur barre commerciale, ratio gravier, ratio sable

### Poteaux
- `type` : Rect. ou Circ. — Rect. | Circ.
- `a` : côté a, ou diamètre si Circ. (m)
- `b` : côté b, sans objet si Circ. (m)
- `hauteur libre` : hauteur libre (m)
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, dosage beton arme, longueur barre commerciale, ratio gravier, ratio sable

### Escaliers — Ferraillage avec logiciel
- `type` : Volée ou Palier — Volée | Palier
- `nombre de marches` : Volée seulement (entier)
- `giron` : giron, Volée seulement (m)
- `hauteur de marche` : hauteur d'une marche, Volée seulement (m)
- `largeur` : largeur de la volée (m)
- `épaisseur` : épaisseur de la paillasse ou du palier (m)
- `longueur palier` : Palier seulement (m)
- `largeur palier` : Palier seulement (m)
- `revêtement marches` : revêtement des marches — nom d'un revêtement du bâtiment
- `revêtement palier` : revêtement du palier — nom d'un revêtement du bâtiment
- `revêtement sous-face` : revêtement de la sous-face — nom d'un revêtement du bâtiment
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- ferraillage : `bloc N diamètre` (mm), `bloc N nombre`, `bloc N longueur` (longueur d'une barre, m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, dosage beton arme, longueur barre commerciale, ratio gravier, ratio sable

### Escaliers — Ferraillage manuel
- `type` : Volée ou Palier — Volée | Palier
- `nombre de marches` : Volée seulement (entier)
- `giron` : giron, Volée seulement (m)
- `hauteur de marche` : hauteur d'une marche, Volée seulement (m)
- `largeur` : largeur de la volée (m)
- `épaisseur` : épaisseur de la paillasse ou du palier (m)
- `longueur palier` : Palier seulement (m)
- `largeur palier` : Palier seulement (m)
- `revêtement marches` : revêtement des marches — nom d'un revêtement du bâtiment
- `revêtement palier` : revêtement du palier — nom d'un revêtement du bâtiment
- `revêtement sous-face` : revêtement de la sous-face — nom d'un revêtement du bâtiment
- `nombre` : nombre d'ouvrages identiques (entier)
- `niveau` : nom d'un niveau du bâtiment
- `diamètre lit 1 sens b` : lit 1, sens b (entier, mm)
- `espacement lit 1 sens b` : lit 1, sens b (m)
- `diamètre lit 1 sens l` : lit 1, sens L (entier, mm)
- `espacement lit 1 sens l` : lit 1, sens L (m)
- `diamètre lit 2 sens b` : lit 2, sens b (entier, mm)
- `espacement lit 2 sens b` : lit 2, sens b (m)
- `diamètre lit 2 sens l` : lit 2, sens L (entier, mm)
- `espacement lit 2 sens l` : lit 2, sens L (m)
Réglages : coefficient perte acier, coefficient perte beton, coefficient perte coffrage, dosage beton arme, longueur barre commerciale, ratio gravier, ratio sable

### Travaux préparatoires
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
Lignes habituelles du logiciel : "Installation et repli du chantier" (FF) ; "Implantation du plan" (Ens) ; "Dossier d'exécution et plan de récolement" (FF)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Toiture et charpente
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Lignes habituelles du logiciel : "Fourniture et pose de bac alu sur charpente bois, y compris toutes sujétions" (m²) ; "Fourniture et pose de toiture en tôle alu-zinc" (m²) ; "Fourniture et pose de ferme métallique" (U)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Électricité — courant fort
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Lignes habituelles du logiciel : "Mise à la terre du bâtiment par ceinturage en fond de fouille" (Ens) ; "Coffret électrique équipé, avec ses protections" (Ens) ; "Tubage, filerie et installation, y compris toutes sujétions" (Ens) ; "Lampe LED de 120 cm" (U) ; "Lampe LED de 60 cm" (U) ; "Lampe LED de 60 cm étanche" (U) ; "Lampe hublot" (U) ; "Spot lumineux" (U) ; "Interrupteur simple allumage" (U) ; "Interrupteur double allumage" (U) ; "Interrupteur va-et-vient" (U) ; "Prise de courant 2P+T" (U) ; "Prise de courant 2P+T étanche" (U)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Électricité — courant faible
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Lignes habituelles du logiciel : "Tubage, filerie et installation, y compris toutes sujétions" (Ens) ; "Prise de télévision" (U) ; "Prise RJ45 informatique et téléphone" (U)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Climatisation et ventilation
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Lignes habituelles du logiciel : "Tubages et fileries (liaisons frigorifiques, câbles, évacuation des condensats)" (Ens) ; "Climatiseur split mural 1,5 CV" (U) ; "Climatiseur split mural 2 CV" (U) ; "Brasseur d'air" (U)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Sécurité incendie
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Lignes habituelles du logiciel : "Extincteur ABC de 6 kg" (U) ; "Détecteur de fumée" (U) ; "Bloc de secours (BAES)" (U)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Plomberie sanitaire
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Lignes habituelles du logiciel : "Évacuation des eaux usées et des eaux pluviales, y compris toutes sujétions" (Ens) ; "Alimentation en eau froide" (Ens) ; "WC à l'anglaise à chasse basse" (U) ; "Lavabo simple complet avec robinetterie" (U) ; "Lave-main complet avec robinetterie" (U) ; "Colonne de douche avec robinetterie" (U) ; "Évier complet avec robinet" (U) ; "Glace de lavabo" (U) ; "Porte-papier hygiénique" (U) ; "Porte-serviette" (U) ; "Porte-savon" (U) ; "Balai et porte-balai pour WC" (U)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

### Autres travaux
- `unité` : unité de la quantité, obligatoire à l'ajout (U, m², ml, Ens, FF…)
- `quantité` : quantité ; sans elle, la ligne n'entre pas dans le devis
- `niveau` : nom d'un niveau du bâtiment
- `observations` : remarque libre
- `nouvelle désignation` : corrige la désignation d'une ligne (avec Modifier)
- `nouveau niveau` : déplace la ligne à un autre niveau (avec Modifier)
Une ligne se désigne par sa désignation, entre guillemets. Ce module n'a ni calcul ni réglage.

## Les autres réglages

- `Régler l'écran Terrassement` : coefficient compactage dallage, coefficient compactage fouilles, coefficient foisonnement deblais, coefficient perte beton, dosage beton proprete, epaisseur beton proprete rigoles, epaisseur brique fondation, hauteur soubassement, largeur fouille rigoles, lineaire fouilles rigoles, profondeur fouille rigoles, ratio gravier proprete, ratio sable proprete, reutiliser terre des fouilles, surlargeur fouilles
- `Régler l'écran Revêtements` : coefficient perte revetements
- `Régler le projet` : date etablissement, indice revision, lieu travaux, maitre oeuvre, maitre ouvrage, nom projet, note entete devis, note total devis, responsable metre, tva devis, variante devis
- valeurs par défaut (`Régler <clé> = <valeur>`) : longueur_barre_commerciale, dosage_beton_arme, dosage_beton_proprete, dosage_beton_dallage, ratio_sable, ratio_gravier, ratio_sable_proprete, ratio_gravier_proprete, coefficient_perte_acier, coefficient_perte_beton, coefficient_perte_coffrage, coefficient_perte_revetements, coefficient_perte_agglos, dosage_ciment_mortier, ratio_sable_mortier, epaisseur_joint_mortier, coefficient_foisonnement_deblais, coefficient_compactage_fouilles, coefficient_compactage_dallage

## Les colonnes des catalogues et des barèmes

- niveaux : code, observations
- revêtements : code, observations, type
- barème des agglos : agglos par paquet ciment, epaisseur, hauteur, longueur, m3 sable par paquet
- barème des fosses : debit, h eau, l comp1, l comp2, l epuration, largeur int, remarque, v eff
