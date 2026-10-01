# Utilisation en ligne de commande

Depuis `AlgoCompiler/` (voir [[Installation]]) :

```bash
cargo run -- exemples/hello.algo
```

Le code Python généré est affiché sur la sortie standard. En cas d'erreur,
un message localisé (ligne, colonne, extrait de code, aide) est affiché sur
`stderr` et le programme rend un code non nul :

```text
Erreur [E101] erreur de syntaxe à boucles.algo:3:1 : token inattendu …
  |
3 | fboucle
  | ^^^^^^^ chaque `si` veut son `fsi` — ajoutez `fsi` avant la fin du bloc
```

Voir [[Erreurs]] pour le catalogue des codes.

## Fichiers d'exemple

Le dossier [`exemples/`](https://github.com/BetterIUTInfoAix/AlgoCompiler/tree/main/AlgoCompiler/exemples)
couvre tout le langage — voir [[Exemples]]. Tous compilent **et**
s'exécutent correctement :

```bash
for f in exemples/*.algo; do echo "--- $f"; cargo run -q -- "$f"; done
```

## Exécuter au lieu de compiler ?

La CLI ne fait que compiler vers Python. Pour **exécuter** directement un
`.algo` (sans Python installé), utilisez le [[Playground]] : bouton
**Exécuter**, avec vos entrées pour `saisir`.
