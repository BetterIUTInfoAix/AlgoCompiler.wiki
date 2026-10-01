# AlgoCompiler — Wiki

Compilateur et interpréteur écrits en Rust pour le langage algorithmique
« papier » de l'IUT d'Aix (projet BetterAlgoPapier). Il **exécute** un
programme `.algo` et le **compile vers Python**.

```text
declarer note : entier <- 12;
si (note >= 10) afficher("reçu");
sinon afficher("raté");
fsi
```

## Démarrage en 30 secondes

**Dans le navigateur** (rien à installer) : ouvrez le
[Playground](https://betteriutinfoaix.github.io/AlgoCompiler/), choisissez
l'exemple « saisir + pour », remplissez les entrées, cliquez **Exécuter**.

**En ligne de commande** :

```bash
git clone https://github.com/BetterIUTInfoAix/AlgoCompiler.git
cd AlgoCompiler/AlgoCompiler
cargo run -- exemples/hello.algo
```

## Sommaire

- [[Installation]] — prérequis, compilation, tests ;
- [[Utilisation-CLI]] — compiler un `.algo`, lire les erreurs ;
- [[Playground]] — exécuter et compiler dans le navigateur ;
- [[Langage-supporte]] — ce que le compilateur accepte (et ses choix) ;
- [[Execution]] — sémantique de l'interpréteur, `saisir`, limites ;
- [[Erreurs]] — catalogue des codes E001 à E301 ;
- [[Exemples]] — tour des programmes fournis ;
- [[Architecture]] — lexer, parser, codegen, interp, pont WASM ;
- [[Contribuer]] — workflow, qualité, CI.

## Liens

- [Dépôt AlgoCompiler](https://github.com/BetterIUTInfoAix/AlgoCompiler) ;
- [Wiki du langage (cours L1)](https://betteriutinfoaix.github.io/Wiki-BetterAlgoPapier/) — la référence pédagogique, ce wiki-ci documente l'outil ;
- [Extension VSCode BetterAlgoPapier](https://betteriutinfoaix.github.io/Wiki-BetterAlgoPapier/extension/installation).
