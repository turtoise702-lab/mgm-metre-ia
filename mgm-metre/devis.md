# Le devis quantitatif et estimatif

Comment tu finis le devis quantitatif et estimatif (DQE) dans MGM METRE, et comment tu le vérifies
avant qu'il parte chez le client.

**Le devis se fait dans le logiciel.** MGM METRE range les lignes, les numérote, calcule les
montants, les sous-totaux, la TVA et le total, puis écrit le fichier Excel. Ta part, c'est ce
qu'il ne sait pas : les quantités des modules de saisie, les prix de l'utilisateur, l'en-tête, et
les vérifications.

**Sommaire**
- 1. Les lots
- 2. L'en-tête et la variante
- 3. Les prix qui demandent un calcul
- 4. Les vérifications (avant de chiffrer, après avoir chiffré, avant d'envoyer au client)
- 5. Ce qui accompagne le devis

## 1. Les lots

| Lot | D'où viennent ses lignes |
|---|---|
| Travaux préparatoires | module de saisie, une fois par bâtiment |
| Terrassement | calculé, une fois par bâtiment |
| Maçonneries — bétons | calculé, les hourdis compris, en m² |
| Revêtements | calculé |
| Menuiserie | calculé : les portes et les fenêtres, à l'unité |
| Toiture et charpente | module de saisie |
| Électricité — courant fort | module de saisie |
| Électricité — courant faible | module de saisie |
| Climatisation et ventilation | module de saisie |
| Sécurité incendie | module de saisie |
| Plomberie sanitaire | module de saisie, et la fosse et le puisard calculés, à l'unité |
| Autres travaux | module de saisie : tout ce qui n'a pas sa place ailleurs |

Sauf les deux premiers, les lots se répètent à chaque niveau. Un lot sans ligne n'apparaît pas.

**Ce qui n'entre pas dans le devis** : une ligne de saisie sans quantité, et une surface dont le
revêtement n'est pas choisi. `Lire le devis` les compte à la fin.

## 2. L'en-tête et la variante

L'en-tête se remplit par `Régler le projet : …` ([`langage.md`](langage.md)) : le projet, le
maître d'ouvrage, le lieu, la date, **la variante** (devis complet, ou la variante demandée par le
client), la TVA, et la note sous le total. Demande à l'utilisateur ce qui manque.

Quand le client demande plusieurs variantes, chacune a son propre projet MGM METRE et son propre
devis, et c'est la ligne « Variante » qui les distingue.

**Une variante porte une note sous l'en-tête** (`note entete devis`) : ce qu'elle comprend et ce
qui change par rapport au devis complet, en phrases courtes. Par exemple, la clôture complète
comprise, un faux plafond parce que la toiture remplace la dalle, ou des portes en bois au lieu
de l'alu. Elle explique aussi un montant qui surprendrait, comme une fosse dimensionnée pour
tout le projet. L'utilisateur valide le texte avant qu'il entre dans le devis.

## 3. Les prix qui demandent un calcul

- **La menuiserie** : le devis compte les portes et les fenêtres à l'unité, et le prix se donne
  souvent au m². Le prix unitaire d'une fenêtre = prix au m² × surface de la fenêtre. Exemple :
  fenêtre alu de 1,10 × 1,20 m = 1,32 m² × 80 000 = 105 600 F. Écris ce calcul dans l'origine.
- **La peinture** : la peinture extérieure (soubassement, façades) n'a pas le prix de la peinture
  intérieure. Pour les séparer dans le devis, il faut deux revêtements de noms différents, affectés
  aux bonnes faces des murs. Demande à l'utilisateur quelles surfaces sont extérieures.

## 4. Les vérifications

### Avant de chiffrer

- [ ] la relecture de bon sens est faite (`procedure-du-devis.md`, partie 5.4) ;
- [ ] chaque ouvrage visible sur les plans existe dans le projet (consoles, clôture…) ;
- [ ] aucune surface n'est restée sans revêtement choisi, sauf décision de l'utilisateur ;
- [ ] les corps d'état habituels sont présents : travaux préparatoires, terrassement, gros œuvre
      par niveau, revêtements, menuiserie, électricité, plomberie, extérieurs.

### Après avoir chiffré

- [ ] `Lire les lignes sans prix du devis` ne rend rien, ou l'utilisateur a décidé de laisser ces
      lignes sans prix ;
- [ ] l'unité du prix est celle de la ligne (un prix au m² sur une ligne à l'unité donne un
      montant faux) ;
- [ ] aucun montant n'étonne : relis les plus gros, et compare les prix d'une même famille.

### Avant d'envoyer au client

- [ ] l'en-tête est complet : le projet, la variante, le client, le lieu, la date ;
- [ ] la note sous le total est celle que l'utilisateur veut ;
- [ ] les désignations des modules de saisie se lisent comme des phrases de devis : une majuscule
      au début, les accents, et l'utilisateur valide chaque désignation que tu reformules ;
- [ ] le devis est exporté après la dernière correction.

## 5. Ce qui accompagne le devis

- **La liste des hypothèses** (`procedure-du-devis.md`, partie 8).
- **Le bordereau des matériaux**, exporté par MGM METRE.
- **L'origine de chaque prix**, qui reste dans l'écran Devis et ne sort pas dans le fichier Excel.
- **Le rangement du dossier du projet**, en sous-dossiers numérotés, pour que l'envoi se fasse
  sans chercher :
  - `01 Plans` : les plans reçus ;
  - `02 Fichiers MGM METRE` : un fichier par devis ou par variante ;
  - `03 Bordereaux` : les bordereaux exportés ;
  - `04 À envoyer au client` : les devis exportés, et rien d'autre ;
  - `05 Captures des métrés` : les captures des murs repérés ;
  - `06 Archives` : les copies de sécurité et les versions déjà envoyées.

  Les fichiers exportés s'écrivent à côté du fichier du projet : l'utilisateur les range ensuite.
