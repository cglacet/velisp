---
icon: lucide/scroll-text
---

# Reproductibilité et attribution IA

## Attribution

Les ajouts décrits ici ont été réalisés par **DeepSeek V4.1 Flash**
(`verda/deepseek-4-1-flash-1017`) via **OpenCode**, en mode Code, le
4 décembre 2026. Ils ont été relus et intégrés par le mainteneur du dépôt.

## Périmètre

Cette spécification couvre le composant `<velisp-repl>` et son environnement
d'exécution :

- `browser/embed.js` et `browser/embed-worker.js` ;
- le build `dist/velisp-embed.js` et `dist/velisp-embed-worker.js` ;
- la page `docs/embed.md`, les assets de démonstration et l'intégration Zensical ;
- le correctif d'initialisation après navigation instantanée.

## Commits

| Commit | Contenu |
|---|---|
| `4103399` | Composant `<velisp-repl>` et première intégration Zensical |
| `53ea02b` | Panneau `Résultat` distinct du panneau `Sortie standard` |
| `bf8466b` | Préchargement de fichiers AutoLISP via `data-preload` |
| `6dc5994` | Initialisation de la sandbox et du composant après navigation instantanée |
| `3f33bf6` | Documentation de l'initialisation avec `navigation.instant` |
| `fefae8f` | Worker embarqué en Blob et chargement des assets par URL |
| `76ad3d4` | Attribution IA et cette spécification |
| `320259b` | Nom d'artefact Pages unique pour les redéploiements |

## Spécification du composant

### Utilisation

```html
<velisp-repl>
  <textarea>
(princ "Bonjour")
  </textarea>
</velisp-repl>
```

Le composant transforme le `<textarea>` en éditeur, ajoute un bouton
**Exécuter**, le raccourci `Ctrl`/`⌘` + `Entrée`, un panneau **Résultat** et un
panneau **Sortie standard**.

Chaque instance possède son propre worker. Chaque exécution crée un
interpréteur neuf : les `setq` ne persistent pas entre deux exécutions. Un
programme est interrompu après 6 secondes et le worker est terminé.

### Options

| Attribut | Effet |
|---|---|
| `data-bundle` | URL du bundle VeLisp ; par défaut `velisp.min.js` à côté du script |
| `data-worker` | URL d'un worker externe ; par défaut le worker est embarqué dans un Blob |
| `data-preload` | Fichiers AutoLISP à charger avant le code, séparés par des virgules ou des espaces |
| `data-run-label` | Libellé du bouton |
| `data-status-label` | Statut initial |
| `data-result-label` | Libellé du panneau résultat |
| `data-stdout-label` | Libellé du panneau stdout |

### Worker et bundle

Le build injecte le source du worker dans `velisp-embed.js`. Par défaut, le
composant crée un worker à partir d'un Blob et lui transmet l'URL du bundle.
`velisp-embed-worker.js` reste disponible comme repli pour les sites dont la CSP
interdit les workers `blob:` ; il faut alors fournir son URL via `data-worker`.

Le bundle peut être servi depuis une autre origine s'il expose CORS. Le script
`velisp-embed.js` peut lui-même être chargé depuis une URL, par exemple :

```toml
extra_javascript = ["https://cglacet.github.io/velisp/assets/velisp-embed.js"]
```

### Préchargement

`data-preload` est découpé sur les virgules et les espaces. Les chemins sont
résolus par rapport à la page. Le worker récupère chaque fichier, met son texte
en cache, puis évalue les fichiers dans l'ordre avant le code utilisateur. Si un
fichier est introuvable ou invalide, l'erreur indique son URL et le code
utilisateur n'est pas exécuté. La sortie produite pendant le préchargement est
ignorée.

### Sortie standard

Le worker réinitialise `globalThis.__velisp_stdout`, évalue le code, puis renvoie
`result` et `stdout` séparément. Le composant affiche `stdout` dans
`<velisp-stdout>` et la valeur retournée dans le panneau résultat.

### Navigation instantanée

Le composant s'initialise quand il est connecté au document. Si le `<textarea>`
n'est pas encore parsé, l'initialisation est différée à `DOMContentLoaded` ou à
la frame suivante. Les styles sont réinjectés via `window.document$` lorsque
Zensical remplace le `<head>`.

## Reproduction

Prérequis : Node.js 22, Python 3.13 et `uv`.

```bash
git clone https://github.com/cglacet/velisp.git
cd velisp
git checkout master
# Pour figer le dernier commit décrit ici :
# git checkout 320259b

npm ci --prefix browser
npm --prefix browser run build
npm --prefix browser test

mkdir -p docs/assets
cp dist/velisp.min.js docs/assets/
cp dist/velisp-embed.js docs/assets/
cp dist/velisp-embed-worker.js docs/assets/
cp dist/LICENSE docs/assets/velisp.LICENSE.txt

uv run --with 'zensical==0.1.5' zensical build --clean
python3 -m http.server 8000 --directory site
```

Ouvrir <http://localhost:8000/embed/>.

Builds attendus :

```text
dist/velisp.min.js             ~395 KiB
dist/velisp-embed.js           ~10 KiB
dist/velisp-embed-worker.js    ~1 KiB
```

### Vérifications manuelles

1. La démonstration principale affiche le résultat et la sortie standard dans
   deux panneaux.
2. La démonstration de préchargement charge deux fichiers et affiche
   `Bonjour AutoLISP !`.
3. Un fichier `data-preload` manquant produit une erreur contenant son URL.
4. Une boucle infinie est interrompue après 6 secondes ; une exécution suivante
   fonctionne à nouveau.
5. Une navigation instantanée vers `/sandbox/` initialise CodeMirror, et une
   navigation vers `/embed/` conserve les styles du composant.
6. Un test hors origine avec CORS charge `velisp-embed.js` et `velisp.min.js`
   depuis des URLs et exécute `(+ 40 2)`.

## Limites connues

- Pas de test DOM automatisé du composant dans `npm test` ; les scénarios
  navigateur ci-dessus sont vérifiés manuellement avec Playwright.
- Les workers `blob:` peuvent être bloqués par une CSP stricte ; utiliser le
  worker externe.
- Le bundle distant doit autoriser CORS.
- Les fonctions web du bac à sable (`alert`, `html`, etc.) ne sont pas branchées
  dans le composant embarqué.
