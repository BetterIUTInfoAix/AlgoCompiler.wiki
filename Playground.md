# Playground (navigateur)

Interface web : écrivez un `.algo`, **exécutez-le** directement ou
**compilez-le** vers Python. Tout tourne en local (WebAssembly), sans
serveur. En ligne : <https://betteriutinfoaix.github.io/AlgoCompiler/>.

## Utilisation

1. Au démarrage, l'éditeur est vide : choisissez un exemple dans le menu
   ou écrivez votre code (aucune compilation automatique).
2. **Exécuter** : lance l'interpréteur (voir [[Execution]]). Si votre
   programme contient des `saisir`, remplissez d'abord le champ **Entrées**
   — **une ligne par `saisir`**. S'il manque une entrée, le champ se
   colore en rouge et reçoit le focus.
3. **Compiler** : affiche le Python généré pour la cible choisie
   (Python pour l'instant ; C, C++ et JavaScript sont annoncés « bientôt »).
4. **Copier le résultat** copie le panneau de droite.

Le badge indique l'état : `✓ Exécuté`, `✓ Valide — Python généré`, ou
`✗ Erreur [code]` (voir [[Erreurs]]). Le thème clair/sombre suit le
système (bouton soleil/lune, choix mémorisé).

## En local

```bash
cd playground
./build.sh                    # reconstruit pkg/ après chaque modif du compilateur
python3 -m http.server 8000   # puis http://localhost:8000
```

`pkg/` est généré (ignoré par git). Le déploiement public se fait via
GitHub Pages (workflow `playground.yml`) à chaque push sur `main`.

## Fichiers

- `index.html`, `style.css`, `app.js` : interface (JS vanilla, style
  repris du [wiki du langage](https://betteriutinfoaix.github.io/Wiki-BetterAlgoPapier/)) ;
- `examples.js` : exemples intégrés (recopies de `../AlgoCompiler/exemples/`) ;
- `src/lib.rs` : pont WASM — `compile_algo(source)` et
  `run_algo(source, inputs_json, seed)` renvoient du JSON (voir
  [[Architecture]]).
