# Installation

## Prérequis

- [Rust et Cargo](https://www.rust-lang.org/tools/install) (édition 2024) ;
- pour le playground : [Node.js](https://nodejs.org/) 22+ (fournit `npx`).

Le compilateur lui-même (`AlgoCompiler/`) n'a **aucune dépendance externe**.

## Récupérer le projet

```bash
git clone https://github.com/BetterIUTInfoAix/AlgoCompiler.git
cd AlgoCompiler/AlgoCompiler
```

## Compiler et tester

```bash
cargo run -- exemples/hello.algo   # compile hello.algo vers Python
cargo test                          # 122 tests (lexer, parser, codegen, interp)
cargo check                         # vérification rapide, sans binaire
```

## Qualité (mêmes options que la CI)

```bash
cargo fmt
cargo clippy --all-targets --all-features -- -D warnings
```

## Playground (WebAssembly)

```bash
cd playground
./build.sh                    # npm install + wasm-pack build -> pkg/
python3 -m http.server 8000
```

Ouvrez ensuite `http://localhost:8000`. Voir [[Playground]].
