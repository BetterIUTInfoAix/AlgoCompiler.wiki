# Contribuer

## Workflow

1. Une branche par sujet, petits commits en français (`feat:`, `fix:`, `docs:`…) ;
2. avant de pousser, depuis `AlgoCompiler/` (et `playground/` pour le pont) :
   ```bash
   cargo fmt
   cargo clippy --all-targets --all-features -- -D warnings
   cargo test
   ```
3. PR vers `main` : la CI (tests + clippy + build WASM) doit être verte ;
   le playground est redéployé automatiquement.

## Conventions

- Messages d'erreur en français, localisés (`Span`), avec aide actionnable ;
- mots-clés insensibles à la casse côté lexer, nouveaux mots-clés à
  synchroniser dans `errors.rs` (`KEYWORDS`, suggestions) ;
- chaque syntaxe = tests parser + codegen (+ interp si exécutable) ;
- `examples.js` du playground recopie `AlgoCompiler/exemples/`.

## Feuille de route

- Nouveaux générateurs (C, C++, JavaScript — le sélecteur du playground les annonce) ;
- vérification des types, portées, initialisation des `out` ;
- tableaux dynamiques (`redimensionner`, `allonger`), utilitaires caractères ;
- enrichir les erreurs et les tests.

## Discuter

- Bugs et idées : [issues](https://github.com/BetterIUTInfoAix/AlgoCompiler/issues) ;
- langage et pédagogie : [Wiki-BetterAlgoPapier](https://github.com/BetterIUTInfoAix/Wiki-BetterAlgoPapier).
