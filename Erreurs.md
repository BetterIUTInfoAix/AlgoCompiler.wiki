# Erreurs

Chaque erreur a un **code stable**, une phase et — sauf `E201` — une
position (ligne, colonne) avec extrait de code et aide. Dans le
[[Playground]], le badge affiche `[code]` et le panneau montre le détail.

## Lexique (`E00x` — le texte n'est pas découpable)

| Code | Sens | Exemple |
|---|---|---|
| `E001` | caractère inconnu (`@`, `#`, `&`…) | `afficher("x"); @` |
| `E003` | chaîne `"…"` non fermée (même ligne) | `afficher("oups);` |
| `E004` | caractère `'…'` non fermé | `x <- 'a;` |
| `E005` | `'…'` ≠ un seul caractère | `x <- 'ab';`, `x <- '';` |
| `E006` | entier trop grand (64 bits) | `x <- 99999999999999999999;` |

## Syntaxe (`E10x` — les tokens ne s'assemblent pas)

| Code | Sens | Exemple |
|---|---|---|
| `E101` | token inattendu (il manque ou dépasse quelque chose ici) | `afficher("salut")` sans `;` en fin de fichier → voir `E102` ; `affichr("x");` → aide « vouliez-vous dire `afficher` ? » |
| `E102` | fin de fichier prématurée (bloc incomplet) | `si …` sans `fsi`, `pour …` sans `ffaire`, `fonction …` sans `fin` |

Le cas classique : un `si` multi-lignes sans `fsi`, ou une garde
oubliée — l'aide dit explicitement `chaque «si» veut son «fsi»`.
(Rappel : la forme courte `si (cond) instruction;` sur une ligne n'a pas
besoin de `fsi` — voir [[Langage-supporte]].)

## Entrée/sortie (`E201`)

Lecture du fichier `.algo` impossible (chemin, droits). CLI uniquement.

## Exécution (`E301` — le programme tourne puis échoue)

Erreur de l'interpréteur ([[Execution]]) : pas de position, juste un
message :

- `saisir : aucune entrée fournie pour «x»` → ajoutez une ligne dans les entrées ;
- `variable inconnue «x»` → `declarer` oublié ;
- `boucle infinie ?` (limite de 5 000 000 d'instructions), récursion trop profonde ;
- `division par zéro`, `` `modulo` par zéro », `indice … hors bornes` ;
- `on ne modifie pas la constante «K»`, `«f» est une fonction : récupérez sa valeur`, `le paramètre «n» (out) n'a jamais reçu de valeur`…
