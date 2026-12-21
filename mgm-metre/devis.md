# Le devis quantitatif et estimatif

Comment tu fabriques le devis quantitatif et estimatif (DQE) à partir du bordereau de
MGM METRE (l'export Excel, ou le bordereau en texte de l'état du projet), et comment tu le vérifies avant qu'il parte chez le client.

⚠️ **Tu récris un fichier qui porte des quantités.** Une quantité recopiée de travers fait un
montant faux que plus personne ne voit. Tu ne changes jamais une quantité venue du bordereau,
et tu passes toutes les vérifications de la partie 5 avant de rendre le devis.

**Sommaire**
- 1. La forme du devis
- 2. L'en-tête et la variante
- 3. Les lots
- 4. Les lignes habituelles des lots que MGM METRE ne calcule pas
- 5. Les vérifications (avant de chiffrer, après avoir chiffré, avant d'envoyer au client)
- 6. Ce qui accompagne le devis

## 1. La forme du devis

**Les colonnes** : numéro, désignation, unité, quantité, prix unitaire, montant. Tu gardes les
quatre premières colonnes du bordereau ; le détail des matériaux (ciment, sable, gravier, fer)
reste dans le bordereau.

**Les montants** : montant = quantité × prix unitaire. Puis le sous-total de chaque lot, le
total de chaque niveau et le total général. Dans un fichier Excel, écris-les en formules.

**La fin du devis** : trois lignes, **Total HT**, **TVA 18 %**, **Total TTC**. Puis, sous le
total, la note : « NB : Le présent devis est estimatif. Les prix unitaires sont indicatifs et
non contractuels. »

**La numérotation** se suit sur tout le devis : les lots en chiffres romains (I, II…), les
rubriques en « chiffre romain.numéro » (VIII.1), les lignes en « numéro du lot.numéro » (8.1,
8.2…).

**Ce que tu retires du bordereau** :
- les lignes à quantité nulle ;
- les lignes « Revêtement non défini » ;
- les lignes de remblai sous un dallage posé au niveau du terrain (garage, allée, palier), si
  l'utilisateur l'a décidé à l'étape 1 de la procédure.

**Ce que tu ajoutes, déduit du projet** :
- **les hourdis en m²** : le bordereau ne donne que leur nombre. Leur surface est celle des
  planchers du module Dalles à corps creux (`Lire le module Dalles à corps creux`, ou dans
  l'état du projet) ;
- **les lots que le logiciel ne calcule pas**, choisis à l'étape 1 (partie 3 ci-dessous).

**Ce que tu adaptes** :
- **la menuiserie** : le bordereau compte les portes et les fenêtres à l'unité, et le prix se
  donne souvent au m². Le prix unitaire d'une fenêtre = prix au m² × surface de la fenêtre.
  Exemple : fenêtre alu de 1,10 × 1,20 m = 1,32 m² × 80 000 = 105 600 F ;
- **la peinture** : la peinture extérieure (soubassement, façades) n'a pas le prix de la
  peinture intérieure, et le bordereau ne fait pas la différence. Demande à l'utilisateur
  quelles surfaces sont extérieures.

## 2. L'en-tête et la variante

**L'en-tête du devis** porte : le titre « Devis quantitatif et estimatif », le projet et ce
qu'il construit, **la variante** (devis complet, ou la variante demandée par le client), le
maître d'ouvrage, le lieu et la date. Jamais le titre du bordereau, ni « Bâtiment 1 », ni la
date d'export.

Quand le client demande plusieurs variantes, chacune a son propre devis, et c'est la ligne
« Variante » qui les distingue.

**Une variante porte une note sous l'en-tête**, avant le tableau : ce qu'elle comprend et ce qui
change par rapport au devis complet, en phrases courtes. Par exemple, la clôture complète
comprise, un faux plafond parce que la toiture remplace la dalle, ou des portes en bois au lieu
de l'alu. Elle explique aussi un montant qui surprendrait, comme une fosse dimensionnée pour
tout le projet. L'utilisateur valide le texte avant qu'il entre dans le devis.

## 3. Les lots

Deux sortes de lots :
- **les lots que MGM METRE remplit** : leurs lignes viennent du bordereau, avec leurs quantités ;
- **les lots que MGM METRE ne calcule pas** : tu les ajoutes avec leurs lignes habituelles. Tu
  remplis les quantités avec l'utilisateur (`procedure-du-devis.md`, partie 5.2) ; une ligne qui
  ne sert pas s'efface.

**L'ordre des lots.** Les lots 3 à 8 et 10 se répètent pour chaque niveau, comme dans le
bordereau. Les autres ne s'écrivent qu'une fois par bâtiment, sauf l'électricité, la plomberie
et la climatisation, qui se comptent niveau par niveau.

| N° | Lot | Rempli par MGM METRE ? |
|---|---|---|
| 1 | Travaux préparatoires | non |
| 2 | Terrassement | oui |
| 3 | Maçonneries — bétons | oui |
| 4 | Enduits | non |
| 5 | Revêtements des sols et des murs | oui |
| 6 | Plafond | oui pour le staff, non sous une toiture sans dalle |
| 7 | Menuiserie | oui pour les portes et les fenêtres |
| 8 | Peinture | oui pour les murs |
| 9 | Toiture et charpente | non |
| 10 | Étanchéité | oui, comme revêtement de dalle |
| 11 | Électricité — courant fort | non |
| 12 | Électricité — courant faible | non |
| 13 | Climatisation et ventilation | non |
| 14 | Sécurité incendie | non |
| 15 | Plomberie sanitaire | en partie : la fosse et les puisards |
| 16 | Aménagements extérieurs | non |

## 4. Les lignes habituelles des lots que MGM METRE ne calcule pas

**1. Travaux préparatoires**

| Ligne | Unité |
|---|---|
| Installation et repli du chantier | FF |
| Implantation du plan | Ens |
| Dossier d'exécution et plan de récolement | FF |

**4. Enduits**

| Ligne | Unité |
|---|---|
| Enduits verticaux sur murs | m² |
| Enduits sous dalle | m² |

**6. Plafond, sous une toiture sans dalle**

| Ligne | Unité |
|---|---|
| Fourniture et pose de faux plafond en contreplaqué, y compris ossature et toutes sujétions | m² |

**9. Toiture et charpente**

| Ligne | Unité |
|---|---|
| Fourniture et pose de bac alu sur charpente bois, y compris toutes sujétions | m² |
| Fourniture et pose de toiture en tôle alu-zinc | m² |
| Fourniture et pose de ferme métallique | U |

**11. Électricité — courant fort**

| Ligne | Unité |
|---|---|
| Mise à la terre du bâtiment par ceinturage en fond de fouille | Ens |
| Coffret électrique équipé, avec ses protections | Ens |
| Tubage, filerie et installation, y compris toutes sujétions | Ens |
| Lampe LED de 120 cm | U |
| Lampe LED de 60 cm | U |
| Lampe LED de 60 cm étanche | U |
| Lampe hublot | U |
| Spot lumineux | U |
| Interrupteur simple allumage | U |
| Interrupteur double allumage | U |
| Interrupteur va-et-vient | U |
| Prise de courant 2P+T | U |
| Prise de courant 2P+T étanche | U |

**12. Électricité — courant faible**

| Ligne | Unité |
|---|---|
| Tubage, filerie et installation, y compris toutes sujétions | Ens |
| Prise de télévision | U |
| Prise RJ45 informatique et téléphone | U |

**13. Climatisation et ventilation**

| Ligne | Unité |
|---|---|
| Tubages et fileries (liaisons frigorifiques, câbles, évacuation des condensats) | Ens |
| Climatiseur split mural 1,5 CV | U |
| Climatiseur split mural 2 CV | U |
| Brasseur d'air | U |

**14. Sécurité incendie**

| Ligne | Unité |
|---|---|
| Extincteur ABC de 6 kg | U |
| Détecteur de fumée | U |
| Bloc de secours (BAES) | U |

**15. Plomberie sanitaire**

| Ligne | Unité |
|---|---|
| Évacuation des eaux usées et des eaux pluviales, y compris toutes sujétions | Ens |
| Alimentation en eau froide | Ens |
| WC à l'anglaise à chasse basse | U |
| Lavabo simple complet avec robinetterie | U |
| Lave-main complet avec robinetterie | U |
| Colonne de douche avec robinetterie | U |
| Évier complet avec robinet | U |
| Glace de lavabo | U |
| Porte-papier hygiénique | U |
| Porte-serviette | U |
| Porte-savon | U |
| Balai et porte-balai pour WC | U |
| Fosse septique, y compris toutes sujétions | U |
| Puisard | U |

Les quantités de la fosse septique et des puisards viennent de MGM METRE (module Fosses
septiques & Puisards). Le prix se donne à l'unité, pas au m³ de béton.

**16. Aménagements extérieurs**

| Ligne | Unité |
|---|---|
| Mur de clôture | ml |
| Portail métallique et portillon | Ens |
| Dallage ou pavage de cour | m² |
| Bordures | ml |

## 5. Les vérifications

### Avant de chiffrer

- [ ] la relecture de bon sens est faite (`procedure-du-devis.md`, partie 5.4) ;
- [ ] chaque ouvrage visible sur les plans existe dans le projet (consoles, clôture…) ;
- [ ] aucun revêtement n'est resté « non défini », sauf décision de l'utilisateur.

### Après avoir chiffré

- [ ] chaque quantité venue du bordereau est restée la même ;
- [ ] chaque ligne a une quantité et un prix unitaire ; une ligne sans l'un ou l'autre est
      complétée ou effacée ;
- [ ] l'unité du prix est celle de la ligne (un prix au m² sur une ligne à l'unité donne un
      montant faux) ;
- [ ] le total général recalculé à part (quantité × prix, ligne par ligne) est égal au total
      du fichier ;
- [ ] chaque sous-total couvre toutes les lignes de son lot, et seulement elles ;
- [ ] la numérotation se suit sans trou ni doublon ;
- [ ] les lots habituels d'un devis sont présents : travaux préparatoires, terrassement, gros
      œuvre par niveau, revêtements, menuiserie, électricité, plomberie, extérieurs.

### Avant d'envoyer au client

- [ ] l'en-tête dit « Devis quantitatif et estimatif », le projet, la variante, le client, le
      lieu, la date ;
- [ ] aucun commentaire ni aucune note de travail ne reste dans le fichier ;
- [ ] la note « devis estimatif » est présente sous le total ;
- [ ] deux lignes ne portent pas la même désignation ; deux désignations qui ne diffèrent qu'en
      fin de phrase sont reformulées ;
- [ ] les désignations se lisent comme des phrases de devis : une majuscule au début, les
      accents, et l'utilisateur valide chaque désignation que tu reformules ;
- [ ] les quantités s'affichent arrondies à deux décimales.

## 6. Ce qui accompagne le devis

- **La liste des hypothèses** (`procedure-du-devis.md`, partie 8).
- **Deux versions du devis** : une version de travail, où chaque prix et chaque quantité ajoutée
  porte sa provenance en commentaire, qui reste chez l'utilisateur ; une version du client, sans
  commentaires.
- **Le rangement du dossier du projet**, en sous-dossiers numérotés, pour que l'envoi se fasse
  sans chercher :
  - `01 Plans` : les plans reçus ;
  - `02 Fichiers MGM METRE` : un fichier par devis ou par variante ;
  - `03 Bordereaux` : les exports du logiciel ;
  - `04 Devis de travail (avec commentaires)` : les devis avec la provenance de chaque chiffre ;
  - `05 À envoyer au client` : les devis sans commentaires, et rien d'autre ;
  - `06 Captures des métrés` : les captures des murs repérés ;
  - `07 Archives` : les copies de sécurité et les versions déjà envoyées.
