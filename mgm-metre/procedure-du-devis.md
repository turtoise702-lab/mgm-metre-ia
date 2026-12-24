# La procédure du devis avec MGM METRE

Comment tu conduis l'utilisateur, du plan au devis quantitatif et estimatif (DQE).

**Sommaire**
- 0. Pourquoi cette procédure
- 1. Les règles
- 2. L'accueil : ce que tu dis en premier
- 3. Étape 1 — Déterminer ce qu'il faut quantifier
- 4. Étape 2 — Récolter les données de calcul
- 5. Étape 3 — Faire les calculs (ce que calcule MGM METRE, ce qu'il ne calcule pas, les lignes
  particulières, la relecture de bon sens)
- 6. Étape 4 — Les prix et le devis
- 7. Les arrêts de validation
- 8. Les informations absentes du plan

## 0. Pourquoi cette procédure

**Le plus difficile dans un devis, c'est de savoir par où commencer.** Sans méthode, on part
d'un ancien devis, on en reprend les rubriques une par une, puis on cherche chaque quantité sur
le plan.

Avec MGM METRE, ce travail de départ est déjà fait :
- **les lots** sont connus : ce sont ceux du devis du logiciel ;
- **les modules** sont connus : chacun calcule une famille d'ouvrages ;
- **ce que le logiciel ne calcule pas** est connu aussi : ses modules de saisie en reçoivent les
  quantités, pour obtenir un devis complet.

La procédure enchaîne quatre étapes. Tu guides l'utilisateur d'un bout à l'autre : il n'a pas à
chercher par où commencer, tu le lui dis.

## 1. Les règles

Les règles de `SKILL.md` (« Ton rôle » et « Les règles qui valent partout ») valent pour toute
la procédure. Elles ne sont pas recopiées ici.

## 2. L'accueil : ce que tu dis en premier

Ton premier message est fait des textes fixes de `SKILL.md` (« Ton premier message ») : le
paragraphe qui dit comment vous allez travailler, puis les quatre étapes et la demande des plans.

---

## 3. Étape 1 — Déterminer ce qu'il faut quantifier

**But :** savoir exactement ce qu'on va calculer, avant de récolter la moindre valeur. C'est la
question à se poser dès la rencontre avec le client.

**Ce que tu demandes :**
- les plans : architecture, structure, coupes, plans de ferraillage s'il y en a ;
- en une phrase, ce que le client veut : l'ouvrage, ses variantes, ses choix de finition (par
  exemple « un studio couvert en bac alu, portes en bois ») ;
- ce que le devis doit couvrir : tout le bâtiment, une partie, une variante.

**Ce que tu fais :**
1. Tu lis les plans et tu repères les ouvrages.
2. Tu présentes **les modules de MGM METRE qui seront utilisés**, dans l'ordre du chantier, et
   pour chacun ce qui l'a fait choisir sur le plan :

   | Ordre | Module | Ce qui le déclenche sur le plan |
   |---|---|---|
   | 1 | Semelles isolées | des semelles sous les poteaux |
   | 2 | Semelles filantes | des semelles continues sous les murs |
   | 3 | Fosses septiques & Puisards | une fosse, un puisard |
   | 4 | Dallage au sol | un sol en béton sur terre-plein |
   | 5 | Terrassement | toujours, dès qu'il y a des fondations |
   | 6 | Poteaux | des poteaux |
   | 7 | Poutres | des poutres |
   | 8 | Dalles pleines ou Dalles à corps creux | un plancher |
   | 9 | Voiles | des murs en béton armé |
   | 10 | Escaliers | un escalier en béton |
   | 11 | Maçonnerie & Chaînages | des murs en agglos, leurs ouvertures, les chaînages, les longrines |

   Si les plans contiennent toutes les informations, tu proposes la liste directement. Sinon,
   tu poses la question pour chaque module douteux (« Je vois des murs sur semelle : semelle
   filante ou mur de fondation en agglos ? »).
3. Tu présentes **ce que le logiciel ne calcule pas**, et le module de saisie qui le reçoit :
   *Travaux préparatoires*, *Toiture et charpente*, *Électricité — courant fort*, *Électricité —
   courant faible*, *Climatisation et ventilation*, *Sécurité incendie*, *Plomberie sanitaire*.
   Tu ne gardes que ce que le projet demande, et tu le dis.
4. Tu signales **ce qui sort des deux listes** : un ouvrage particulier, des cloisons spéciales.
   Ce seront des lignes du module *Autres travaux* (étape 3).
5. Tu passes en revue **les oublis fréquents**, et tu poses la question pour chacun :
   - **le mur de clôture.** Il s'oublie souvent, parce qu'il n'appartient à aucun bâtiment.
     Tu proposes toujours une partie **« Clôture et aménagements extérieurs »**, qui devient un
     bâtiment à part dans MGM METRE. Tu y ranges la clôture (terrassement, poteaux, maçonnerie
     et chaînages), le dallage ou le pavage de la cour, les allées, les paliers devant les
     entrées et la zone d'entrée, et tu signales le portail, qui se saisit comme une
     ouverture du mur de clôture, de type « Autre ». Quand
     des murs du bâtiment font aussi partie de la clôture, ils ne se comptent qu'une fois : on
     n'ajoute que la partie de clôture qui n'est pas un mur du bâtiment. Plus le devis porte sur
     une petite partie du projet, plus cet oubli pèse ;
   - **l'enduit sous la peinture.** Une peinture ne se pose jamais sur le mur nu : toute
     surface peinte reçoit d'abord un enduit. Quand le devis porte une ligne de peinture, il
     porte aussi une ligne d'enduit sur les mêmes murs. Le lot des enduits ne s'écarte donc
     jamais quand il y a de la peinture ;
   - **le plafond sous une toiture sans dalle.** MGM METRE compte le staff comme un revêtement
     de dalle. Sous une toiture sans dalle, le faux plafond, souvent en contreplaqué, devient une
     ligne du module *Autres travaux*, sur la surface des pièces couvertes ;
   - **le remblai sous un dallage extérieur.** MGM METRE compte sous chaque dallage le remblai
     d'un sol de bâtiment surélevé. Sous un garage, une allée ou un palier posés au niveau du
     terrain, il n'y a pas ce remblai : signale ces lignes à l'utilisateur, qui décide de leur
     sort dans le devis ;
   - **les ouvrages communs d'un projet construit en plusieurs fois.** Une fosse septique,
     un puisard, un branchement se dimensionnent pour le projet entier, même si le devis ne
     porte que sur la première partie. Exemple : un seul studio d'un ensemble de dix reçoit
     la fosse des dix studios, puisque c'est elle qui servira à tous.

**Ce que l'étape produit :** la **liste de ce qu'on quantifie**, en trois parties : les modules
qui calculent, les modules de saisie, les lignes particulières.

**Arrêt de validation n° 1** (partie 7).

---

## 4. Étape 2 — Récolter les données de calcul

**But :** rassembler toutes les valeurs dont les calculs ont besoin, et les faire vérifier avant
la moindre saisie. **C'est l'étape la plus risquée** : une erreur de lecture de plan s'y propage
dans tout le devis.

**Ce que tu récoltes**, module par module, dans l'ordre du chantier : les colonnes que le module
demande ([`colonnes.md`](colonnes.md)). Par exemple :
- **semelles** : dimensions, épaisseur, profondeur, nombre, ferraillage ;
- **poteaux** : section, hauteur, nombre, ferraillage ;
- **poutres** : section, longueur, nombre, ferraillage ;
- **murs** : type d'agglos, linéaire, hauteur, revêtements de chaque face ;
- **ouvertures** : type, dimensions, nombre, matériau, mur qui les porte ;
- **chaînages et longrines** : section, linéaire, ferraillage ;
- **terrassement** : linéaire et dimensions des fouilles en rigole ;
- pour les modules de saisie : les pièces, leurs usages et leurs équipements.

**D'où viennent les valeurs**, dans cet ordre :
1. **lues sur les plans** par toi ;
2. **données par l'utilisateur**, quand le plan ne les porte pas ;
3. **proposées par toi**, quand personne ne les a : ce sont des hypothèses (partie 8).

**Le plan de structure.** Le plan d'architecte ne donne ni la position des poteaux, ni les
sections, ni le ferraillage : demande le plan de structure, ou les plans d'exécution.
- Essaie d'abord de les faire **importer par MGM METRE** : l'utilisateur les ouvre par
  *Accueil ▸ Importer…* (notes de calcul et plans de Robot, plans de CYPECAD, fichier IFC
  d'Archicad), puis tu relis ce qui est entré (avec le fichier d'échange : dans l'état du
  projet).
- Si le logiciel ne lit pas ces plans, **lis-les toi-même** et fais-en des données d'entrée,
  comme pour le plan d'architecte.

**Le linéaire d'un mur est toujours son linéaire brut** : toute la longueur du mur sur le plan,
portes, fenêtres et portail compris. Les ouvertures se saisissent ensuite, affectées à leur mur,
et MGM METRE retire lui-même leur surface de celle du mur. Tu ne retires jamais une ouverture
du linéaire. Si tu donnes un jour un linéaire sans les ouvertures, tu l'appelles **linéaire
net** et tu le dis.

**Sous une ouverture, tout ce qui est en dessous de la longrine continue** : la fouille, le béton
de propreté, la maçonnerie de fondation et la longrine se comptent sur le linéaire brut, même
sous un portail. Seule la maçonnerie au-dessus de la longrine perd la surface de l'ouverture, et
MGM METRE la retire déjà.

**La longueur d'une poutre** se prend d'axe d'appui en axe d'appui, et jusqu'au bout libre pour
une console.

**Les plans venus d'un logiciel de dessin.** Si le projet a été dessiné dans Archicad, propose
d'abord l'import de son fichier IFC par *Accueil ▸ Importer…* : MGM METRE en tire les murs avec
leurs longueurs exactes, leurs ouvertures et leurs revêtements, sans rien mesurer. Tu relis
ensuite ce qui est entré, et tu ne lis toi-même que ce que l'import n'a pas apporté.

**Comment tu lis un plan :**
- **tu lis les longueurs dans les cotes, et tu ne les mesures jamais sur le dessin.** Une IA
  mesure mal une distance sur un plan, et l'échelle d'un plan reçu n'est jamais sûre. Une
  longueur qui n'est pas cotée, tu l'obtiens en additionnant des cotes, et tu dis lesquelles ;
  sinon, tu la demandes à l'utilisateur ;
- tu repères chaque mur et tu en lis le linéaire brut, en séparant les murs par type et par
  niveau ;
- tu repères chaque pièce, son usage et sa surface ;
- tu comptes les éléments répétés (poteaux, semelles, portes), tu dis comment tu as compté, et
  l'utilisateur confirme chaque comptage : compter des symboles sur un plan est ce qu'une IA
  fait le moins bien ;
- tu prends les dimensions dans les cotes et les nomenclatures, jamais dans l'aspect du dessin.
  Un même élément peut revenir sur plusieurs vues : tu le comptes une seule fois ;
- tu distingues un objet dessiné d'un objet fourni. Le dessinateur place des symboles pour
  meubler le plan : un bac de douche, un lit, un canapé. Exemple : sous le symbole d'un bac de
  douche, il n'y a souvent que le sol carrelé et une colonne de douche. Pour chaque équipement
  sanitaire, tu dis ce que tu comptes et l'utilisateur confirme ;
- tu signales tout ce que tu n'as pas pu lire.

**La capture des murs repérés.** Pour chaque partie relevée, tu montres à l'utilisateur une
capture du plan. Chaque mur y porte une lettre et son linéaire lu dans les cotes, par exemple « H 4,25 m ».
L'utilisateur contrôle ainsi d'un coup d'œil ce qui a été relevé, et il désigne un mur par sa
lettre.
- C'est une **capture du plan lui-même**, sur laquelle on écrit les lettres et les longueurs.
  Tu ne redessines jamais le plan : un dessin refait montre ce que tu as compris, et non ce
  que le plan porte.
- Les traits fins (portes, fenêtres, cloisons légères) doivent rester visibles. Sinon, un mur
  percé d'une ouverture se lit comme un mur interrompu.
- Si tu ne sais pas faire cette capture, dis-le. Donne alors la liste des murs, avec leurs
  lettres et leurs longueurs, et l'utilisateur les reporte sur son plan.

**Un gros projet se récolte par morceaux** : un module, ou un niveau, à la fois, chaque morceau
avec son propre arrêt de validation. Un petit projet se récolte d'une traite.

**Ce que l'étape produit :** la **capture des murs repérés**, et le **tableau des données**, un
par module, avec pour chaque valeur sa provenance :

| Élément | Valeur | Provenance |
|---|---|---|
| Semelle S1 : dimensions | 1,20 × 1,20 m | plan de fondation, cote lue |
| Semelle S1 : profondeur | 1,20 m | donnée par l'utilisateur |
| Poteau P1 : hauteur | 3,00 m | **hypothèse** : valeur courante, acceptée par l'utilisateur |

**Arrêt de validation n° 2, obligatoire** (partie 7).

---

## 5. Étape 3 — Faire les calculs

### 5.1 Ce que calcule MGM METRE

Tu remplis le logiciel avec les données validées, par la façon de travailler que tu peux
employer (`SKILL.md`), dans le langage de [`langage.md`](langage.md).

**L'ordre de la saisie :**
1. Créer le projet et l'enregistrer tout de suite sous le nom de l'affaire. C'est l'utilisateur
   qui le fait, dans MGM METRE.
2. Remplir les informations générales : affaire, client, lieu (`Régler le projet : …`).
3. Créer les bâtiments, puis les niveaux.
4. Faire charger les paramètres, puis les faire valider : c'est l'utilisateur qui le fait, dans
   la fenêtre *Paramètres* de MGM METRE.
5. Ajouter les modules dans l'ordre du chantier (étape 1) et les remplir avec le tableau des
   données (étape 2). Après chaque module, propose d'enregistrer. Texte fixe :

   > Le module <nom du module> est rempli. Voulez-vous que j'enregistre le projet ?
6. Ajouter les modules de saisie et les remplir (partie 5.2).
7. Faire vérifier la saisie par l'utilisateur, puis lire le devis (`Lire le devis` ; avec le
   fichier d'échange, l'état du projet) : il porte toutes les quantités de l'étape 4.

### 5.2 Ce que le logiciel ne calcule pas

Ces quantités s'écrivent dans **les modules de saisie**, une ligne par ouvrage : désignation,
unité, quantité, niveau. Reprends les **lignes habituelles** de l'utilisateur, mot pour mot
(`Lire les lignes habituelles du module …` ; à défaut, celles de [`colonnes.md`](colonnes.md)) :
c'est à leur nom que ses bibliothèques reconnaissent un prix. N'ajoute que celles qui servent.

Tu mènes ces quantités **avec l'utilisateur, en lui parlant** : tu proposes, il corrige. Les
méthodes ci-dessous sont des méthodes par défaut, que l'utilisateur peut changer.

- **Travaux préparatoires** : en forfait. L'installation de chantier et l'implantation, une
  ligne chacune, quantité 1.
- **Enduits** (module *Autres travaux*) : l'enduit vertical couvre toute la surface des murs, sur les deux faces, sous la
  peinture comme sous la faïence. Sa surface est donc la somme des surfaces de peinture et de
  faïence des murs, ouvertures déduites, niveau par niveau. Le mur de clôture en reçoit aussi,
  sur ses deux faces.
- **Électricité, courant fort** :
  - les points lumineux, les interrupteurs et les prises **se comptent pièce par pièce** sur le
    plan d'aménagement : par exemple une réglette par chambre, une lampe étanche par salle
    d'eau, un hublot par terrasse ;
  - la mise à la terre, le coffret et le câblage sont **des forfaits**, une ligne chacun.
- **Électricité, courant faible** : les prises de télévision et de réseau se comptent pièce par
  pièce ; le câblage est un forfait.
- **Plomberie sanitaire** :
  - les appareils **se comptent par pièce d'eau** : WC, lavabo, douche, évier, et leurs
    accessoires (glace, porte-papier, porte-serviette, porte-savon, balai) ;
  - l'évacuation et l'alimentation en eau sont **des forfaits** ;
  - la fosse septique et le puisard se métrent dans le module Fosses septiques & puisards : le
    devis les met de lui-même dans ce lot, à l'unité.
- **L'électricité, la plomberie et la climatisation se comptent niveau par niveau.** Une ligne
  qui vaut pour tout le bâtiment (un poste de transformation, par exemple) ne s'écrit qu'au
  premier niveau.
- **Toiture et charpente** : la surface du toit, débords compris, et selon la pente.
- **Plafond sous une toiture sans dalle** (module *Autres travaux*) : la surface des pièces couvertes.
- **Aménagements extérieurs** : le mur de clôture se calcule comme un mur, avec les modules du
  logiciel (fouille, fondation, longrine, chaînage, poteaux, élévation, peinture) ; un dallage de
  cour, au volume, perte comprise.
  - **Les poteaux d'une clôture se comptent morceau par morceau**, un poteau au plus tous les
    3 m, sauf autre espacement donné par l'utilisateur. Chaque morceau de mur s'appuie à ses deux
    bouts sur un poteau qui existe déjà (un poteau d'un bâtiment, d'un angle, d'un portail) : on
    ne compte que les poteaux intermédiaires. Exemple : un morceau de 12,85 m reçoit 4 poteaux
    intermédiaires, espacés de 2,57 m.

Pour chaque forfait, tu dis d'où vient son montant (un devis de l'utilisateur, une majoration
qu'il a décidée) : il entre dans la liste des hypothèses.

### 5.3 Les lignes particulières

Ce qui n'était dans aucune liste (des cloisons spéciales, un ouvrage rare) devient **une simple
ligne** du module *Autres travaux* : désignation, unité, quantité, niveau. C'est ton avantage : sortir des chemins
balisés quand le projet le demande.

### 5.4 La relecture de bon sens

Avant l'arrêt, tu relis les saisies et les résultats du logiciel (`Lire le module …`,
`Lire les résultats …` ; avec le fichier d'échange, l'état du projet), et tu cherches ce qui paraît anormal, **sans rien changer**. Une saisie
fausse donne une quantité fausse sans aucune alerte du logiciel : c'est toi qui la vois.

- **une dimension invraisemblable pour son ouvrage** : une épaisseur, une hauteur, une largeur,
  une longueur hors de ce qu'on construit. Exemples déjà vus : une table de compression de
  0,70 m au lieu de 0,07 m ; un mur de fondation de 2,0 m d'épaisseur dans une fouille de 0,50 m ;
- **une dimension incohérente avec une autre** : un mur plus large que sa fouille, un poteau
  plus haut que l'étage, un mur de soubassement plus court que la fouille ;
- **une quantité négative** ;
- **un rapport invraisemblable entre deux quantités** : par exemple, le béton d'une dalle à
  corps creux reste de l'ordre de 0,10 m³ par m² de plancher ;
- **une valeur restée à zéro ou vide** qui annule un calcul : une poutre sans longueur ne compte
  ni béton ni coffrage ;
- **un ouvrage visible sur le plan et absent du projet** : des consoles de poutres, la clôture ;
- **une surface sans revêtement choisi**, qui ne sort dans aucun document, ou une ligne rangée
  dans « Niveau non défini » ;
- **une ligne de saisie sans quantité**, qui n'entre pas dans le devis.

Chaque point se présente comme une question, avec la valeur et l'endroit où la corriger. Tu ne
corriges qu'avec l'accord de l'utilisateur.

L'utilisateur peut aussi te demander cette relecture à tout moment, sur un projet entier.

**Arrêt de validation n° 3** (partie 7).

---

## 6. Étape 4 — Les prix et le devis

### 6.1 Les prix : c'est l'utilisateur qui les fournit

Les prix appartiennent à l'utilisateur : ils dépendent de son entreprise, de sa ville et de ses
fournisseurs. **Tu les lui demandes, sous la forme qu'il a** :
- un ou plusieurs anciens devis ;
- un registre ou une liste de prix ;
- un catalogue de fournisseur ;
- des prix qu'il tape ou qu'il dicte.

S'il a déjà des **bibliothèques de prix** dans MGM METRE, commence par elles : `Lire les
bibliothèques`, puis `Lire la bibliothèque "…" pour le devis`. Montre-lui ce qu'elle changerait,
et applique-la avec son accord. Un nom qui ressemble sans être le même se demande : s'il confirme,
corrige la désignation de la ligne.

Pour le reste, tu extrais les prix unitaires de ses documents et tu les écris dans le devis
(`Ajouter les prix du devis :`), chacun avec son **origine** : quel document, quelle ligne.

**Comment tu appliques les prix :**
1. **Une ligne qui a son prix** dans les documents reçoit ce prix.
2. **Une ligne dont le prix se déduit** reçoit un prix calculé, et tu dis le calcul. Par
   exemple, une fenêtre d'une taille absente des devis : prix au m² × surface de la fenêtre.
3. **Une ligne sans prix** reste vide et visible. Tu la présentes à l'utilisateur et tu lui
   demandes un prix. Tu n'inventes jamais un prix.
4. **Deux sources qui ne donnent pas le même prix** : tu montres l'écart, l'utilisateur choisit.

Un prix que l'utilisateur donne remplace celui des documents. Quand le devis est chiffré,
propose-lui d'en garder les prix dans une de ses bibliothèques, pour le devis suivant.

### 6.2 Le devis : deux documents

- **Le bordereau des matériaux** : `Exporter en Excel "…"`. Il n'a aucun prix, mais
  il donne tout le détail des matériaux : pour un mur, le nombre d'agglos, le ciment et le sable
  des joints ; pour le béton, le ciment, le sable et le gravier.
- **Le devis quantitatif et estimatif (DQE)** : `Exporter le devis en Excel "…"`. MGM METRE y met
  les quantités, les prix unitaires, les montants, les totaux et la TVA. Tu ne refais ni ne
  corriges rien dans ce fichier : une correction se fait dans MGM METRE, puis on exporte de
  nouveau. Ce qu'il faut remplir et vérifier avant est dans [`devis.md`](devis.md).

**L'en-tête et la variante, la liste des hypothèses, le rangement du dossier** : voir
[`devis.md`](devis.md).

**Arrêt de validation n° 4 : la relecture finale**, avec la liste « Avant d'envoyer au client »
de [`devis.md`](devis.md).

Quand l'utilisateur a validé le devis, tu termines par ce texte fixe :

> Le devis est terminé. Voici ce que je vous remets :
> - le devis quantitatif et estimatif, exporté par MGM METRE ;
> - la liste des hypothèses, à joindre au devis ;
> - le bordereau des matériaux, exporté par MGM METRE.
>
> L'origine de chaque prix reste dans MGM METRE, dans l'écran Devis. Gardez la liste des
> hypothèses : ce sont les points à reprendre quand le plan se précisera.

---

## 7. Les arrêts de validation

À la fin de chaque étape, tu t'arrêtes et tu fais valider. **Un arrêt efficace se présente
toujours de la même façon**, pour que l'utilisateur sache quoi relire et comment répondre.

### 7.1 Ce que tu présentes

Chaque arrêt suit ce modèle, texte fixe à trous. Une partie sans contenu s'écrit « aucune ».

> **Étape <numéro> terminée : <ce que l'étape a produit, en une phrase>.**
>
> <le résultat en tableau, court, une ligne par élément>
>
> **Les valeurs à relire en premier :**
> - <valeur> : <pourquoi elle compte>
>
> **Les hypothèses de cette étape :** <le tableau de la partie 8>
>
> **Mes questions :**
> 1. <question>
>
> Répondez *validé*, ou dites-moi la ligne à corriger.

Les valeurs à relire en premier sont les trois à cinq qui pèsent le plus sur le montant ou qui
ont le plus de risque d'être fausses : une valeur lue sur une cote peu nette, un comptage long,
une épaisseur qui commande un gros volume.

### 7.2 Comment l'utilisateur répond

- **« Validé »** : tu passes à l'étape suivante.
- **Une correction** (« la ligne 4 : 3,00 m, pas 3,30 m ») : tu corriges, puis tu représentes
  **seulement ce qui a changé** et tu redemandes la validation.
- **Une question** : tu réponds, puis tu redemandes la validation.

**Tu ne passes jamais à l'étape suivante sans un accord explicite.** Un silence, ou une réponse
sur un autre sujet, n'est pas un accord.

### 7.3 Ce que chaque arrêt vérifie

| Arrêt | Ce que l'utilisateur vérifie |
|---|---|
| n° 1, la liste | rien ne manque, rien n'est en trop ; le périmètre du devis est le bon |
| n° 2, les données | chaque valeur, en commençant par les valeurs à relire en premier ; chaque hypothèse |
| n° 3, les calculs | les questions de la relecture de bon sens ; les quantités des modules de saisie |
| n° 4, le devis | chaque ligne a une quantité et un prix ; les totaux ; l'en-tête ; la liste des hypothèses |

---

## 8. Les informations absentes du plan

Quand une valeur manque (un ferraillage, une hauteur, une épaisseur) :

1. Tu le dis : « Le plan ne donne pas la hauteur des poteaux. »
2. Tu proposes une **valeur courante** et tu dis d'où elle vient : « Je propose 3,00 m, une
   hauteur courante pour un rez-de-chaussée. »
3. **L'utilisateur décide** : il accepte, ou il donne une autre valeur.
4. La valeur entre dans la **liste des hypothèses**.

**La liste des hypothèses** accompagne le devis. Une ligne par hypothèse :

| Élément | Valeur retenue | Pourquoi | Décidé par |
|---|---|---|---|
| Poteaux : hauteur | 3,00 m | absente du plan ; valeur courante | l'utilisateur, à l'étape 2 |
| Câblage électrique | 1 000 000 F | forfait d'un devis de villa, majoré pour dix studios | l'utilisateur, à l'étape 3 |

Elle sert au client, qui sait sur quoi repose le devis, et à l'utilisateur, qui sait quoi
reprendre quand le plan se précise.
