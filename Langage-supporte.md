# Langage supporté

Le cours de référence reste le [wiki du langage](https://betteriutinfoaix.github.io/Wiki-BetterAlgoPapier/).
Cette page liste ce que **le compilateur accepte**, avec ses choix et
écarts assumés.

## Couverture

| Domaine | Supporté |
|---|---|
| `afficher (…)`, `ligne_suivante;`, `saisir (…)` | ✅ |
| `declarer` (6 types, `<-` initial, `tableau_de`, `constante`) | ✅ |
| Affectations `nom <- …`, `tableau[i] <- …` | ✅ |
| Arithmétique `+ - * /`, parenthèses | ✅ |
| Comparaisons `vaut ne_vaut_pas < > <= >=` | ✅ |
| Logique `et et_alors ou ou_sinon non` (priorités `ou < et < comparaison < arithmétique`) | ✅ |
| `si / sinon_si / sinon / fsi` (+ forme courte, voir ci-dessous) | ✅ |
| `choix_sur … entre cas … autre … fchoix` | ✅ |
| `boucle`, `repeter … jusqua`, `jusqua … faire`, `tant_que`, `pour` (+ `descendant`), `sortie`, `continue` | ✅ |
| `fonction / procedure` (`in out in_out`), `renvoie`, `algorithme debut fin` | ✅ |
| Intégrées `taille modulo rand redimensionner allonger` | ✅ |
| Caractères `rang succ pred toupper tolower isdigit isalpha isalnum isspace ispunct isupper islower` | ✅ |
| Mots-clés insensibles à la casse, commentaires `//` | ✅ |
| Vérification des types / portées | ❌ (roadmap) |

## Choix du compilateur

- **Fonctions sur les caractères** (un argument `caractere`) : `rang` donne
  le code Unicode ; `succ` / `pred` le caractère voisin dans l'ordre Unicode
  (qui suit celui du cours : chiffres < majuscules < minuscules <
  accentués) ; `toupper` / `tolower` ne changent le caractère que si le
  résultat tient en un caractère (`toupper('ß')` rend `ß`) ; `isdigit`,
  `isspace`, `ispunct` ont le sens ASCII du C (`isdigit('²')` est faux) ;
  `isalpha`, `isupper`, `islower` acceptent les lettres accentuées ;
  `isalnum` = lettre ou chiffre. Le Python généré affiche la même chose.

- **Forme courte du `si`** : `si` et son unique instruction sur la même
  ligne → pas de `fsi` (`boucle` + `si (k vaut 2) sortie;` + suite sur les
  lignes suivantes). Sinon, chaque `si` veut son `fsi`.
- **`à` accentué accepté** : `pour (i variant_de 0 à 10)` vaut `… a 10`.
- **Compteur de `pour` implicite** : pas besoin de le déclarer avant.
- **Tableaux indicés dès 0**, comme le Python généré.
- **`/` toujours réel** (`7 / 2` vaut `3.5`), comme en Python.
- **`out` / `in_out`** : Python ne passe pas les scalaires par référence,
  donc `incrementer (c);` génère `c = incrementer(c)` (paramètres `out`
  rendus via `return`, absents de la signature).
- **`saisir`** : convertit selon le type déclaré (`int(input())`,
  `float(input())`, `input()` sinon).
- **`rand(min, max)`** inclus des deux côtés (`random.randint`).
- Annotations Python documentaires (`x: int`), non vérifiées à l'exécution.

## Non supporté pour l'instant

Voir [[Exemples]] pour ce qui marche, et la feuille de route dans
[[Contribuer]].
