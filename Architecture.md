# Architecture

```text
.algo ──▶ lexer ──▶ tokens ──▶ parser ──▶ AST ──┬──▶ codegen ──▶ .py
                                                 └──▶ interp ──▶ sortie
```

| Étape | Dossier | Rôle |
|---|---|---|
| Lexer | `AlgoCompiler/src/lexer/` | texte → tokens localisés (`Token`, `Span`) ; mots-clés insensibles à la casse, `//` ignorés |
| Parser | `AlgoCompiler/src/parser/` | tokens → AST (`Expr`, `Type`, `Statement`, `Program`) ; erreurs `E101`/`E102` avec aides |
| Codegen | `AlgoCompiler/src/codegen/` | AST → Python (`generate_python`) : annotations, `taille→len`, `modulo→%`, `rand→random.randint`, `out/in_out` via `return` |
| Interp | `AlgoCompiler/src/interp.rs` | AST → exécution directe (`run`) : scopes, `saisir`, garde-fous (voir [[Execution]]) |
| Erreurs | `AlgoCompiler/src/errors.rs` | `CompileError` + `E301` exécution : code stable, position, extrait `^^^`, suggestion |
| CLI | `AlgoCompiler/src/main.rs` | `cargo run -- fichier.algo` → Python sur stdout, erreurs sur stderr |
| Pont WASM | `playground/src/lib.rs` | `compile_algo(source)` et `run_algo(source, inputs_json, seed)` → JSON pour le navigateur |

Zéro dépendance externe pour le compilateur (`wasm-bindgen` seulement côté
pont). Le `seed` de `run_algo` vient du JS (`Date.now()`) car `SystemTime`
n'est pas fiable en WASM.

## Playground (détail)

`index.html` + `style.css` (style repris du [wiki du
langage](https://betteriutinfoaix.github.io/Wiki-BetterAlgoPapier) :
primaire `#1e40af`/`#8ea6ff`, fenêtres de code, clair/sombre) + `app.js`
vanilla (édition → **Exécuter** / **Compiler**, entrées `saisir`,
sélecteur de cible). `examples.js` recopie `exemples/`. Build :
`playground/build.sh` (`wasm-pack`, sortie `pkg/`, voir [[Playground]]).

## Tests

122 tests compilateur (`cargo test` dans `AlgoCompiler/` : lexer, parser,
Python généré, exécution) + 9 tests pont (`cargo test` dans
`playground/`). Exigence CI : `cargo fmt` et
`cargo clippy --all-targets --all-features -- -D warnings` sans warning.
