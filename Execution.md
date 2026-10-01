# Exécution (interpréteur)

Le bouton **Exécuter** du [[Playground]] lance l'interpréteur intégré
(`AlgoCompiler/src/interp.rs`) : pas besoin de Python installé. Sa
sémantique suit le Python généré (`/` réel, tableaux dès 0, `et` / `ou`
paresseux).

## Entrées (`saisir`)

Remplissez le champ **Entrées** avant d'exécuter : **une ligne par
`saisir`**, dans l'ordre. La conversion suit le type déclaré :

| Type déclaré | Entrée `14` | Entrée `abc` |
|---|---|---|
| `entier` | `14` | ❌ « n'est pas un entier » |
| `reel` | `14.0` | ❌ « n'est pas un reel » |
| `booleen` | ❌ | `vrai`/`faux` uniquement |
| `string` | `"14"` (texte brut) | texte brut |
| `caractere` | ❌ | un seul caractère |

S'il manque une ligne, l'exécution s'arrête avec :
`E301 — saisir : aucune entrée fournie pour «x»`, et le champ Entrées est
mis en évidence.

## Affichage

`afficher` montre les valeurs façon papier : `vrai`/`faux` (pas
`True`/`False`), `5.0` pour les réels, texte brut sans guillemets,
tableaux `[1, 2]`. `ligne_suivante;` saute une ligne.

## Garde-fous (navigateur)

- **5 000 000 d'instructions max** : une boucle infinie (`boucle fboucle`)
  s'arrête avec `E301 — boucle infinie ?` au lieu de figer l'onglet ;
- **profondeur d'appels max 1 000** (récursion) ;
- erreurs claires : variable inconnue, constante modifiée, indice hors
  bornes, division par zéro, `out` jamais rempli, `renvoie` hors fonction…

## Différences avec le Python généré

- L'interpréteur applique les effets `out`/`in_out` **aussi pour les
  fonctions** (le générateur ne le fait que pour les procédures) — cas
  marginal, la doc recommande des fonctions à paramètres `in` + `renvoie`.
- `modulo` suit le reste signé (style Rust) ; Python utilise `%` (plancher) :
  identiques sur les positifs, différents sur les négatifs.
