# Exemples

Programmes fournis dans [`AlgoCompiler/exemples/`](https://github.com/BetterIUTInfoAix/AlgoCompiler/tree/main/AlgoCompiler/exemples)
— tous **compilent et s'exécutent** correctement (aussi repris dans le
[[Playground]]) :

| Fichier | Contenu |
|---|---|
| `hello.algo` | `afficher` seul — premier test |
| `var.algo` | tous les types, affectations |
| `conditions.algo` | `si / sinon_si / sinon / fsi`, `choix_sur` |
| `boucles.algo` | `pour` (×2 sens), `tant_que`, `repeter`, `jusqua`, `boucle` + garde `si … sortie;` |
| `tableau.algo` | `tableau_de`, `constante`, parcours avec `taille` |
| `routines.algo` | `fonction` (`double`, `est_pair`), `procedure` (`in_out`, `echanger`), `algorithme`, garde courte en boucle |
| `tout.algo` | tout le langage dans un seul fichier |

## Tester un exemple en local

```bash
cd AlgoCompiler
cargo run -- exemples/routines.algo            # voir le Python…
cargo run -- exemples/routines.algo | python3  # … et l'exécuter
```

## Écrire le vôtre

- Démarrez de `hello.algo` ou de l'exemple « saisir + pour » du playground ;
- mots-clés insensibles à la casse, `//` commentaires, `;` en fin
  d'instruction (jamais sur `algorithme debut fin si faire…`) ;
- `pour (i variant_de 0 à 10)` : le `à` accentué est accepté ;
- en cas d'erreur, voir [[Erreurs]].
