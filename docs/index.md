---
icon: lucide/globe
---

# VeLisp dans le navigateur

Ce dépôt est un **fork** de
[ten0s/velisp](https://github.com/ten0s/velisp). Le cœur AutoLISP reste celui
de VeLisp ; le fork ajoute un build navigateur et Web Worker, sans DCL ni
accès au système de fichiers réel.

L'objectif est de pouvoir exécuter du code AutoLISP dans une page web, par
exemple pour tester des accesseurs générés par
[jsonschema-to-autolisp](https://cglacet.github.io/jsonschema_to_autolisp/).

!!! warning "Avertissement IA"

    Les ajouts récents du fork — composant `<velisp-repl>`, sortie standard,
    préchargement, worker embarqué et correctifs de navigation — ont été
    réalisés par **DeepSeek V4.1 Flash** (`verda/deepseek-4-1-flash-1017`) via
    **OpenCode**, en mode Code, puis relus par le mainteneur. La spécification,
    les commits et les commandes de reproduction sont dans
    [Reproductibilité](reproducibility.md).

## Ce que contient le fork

- un bundle `dist/velisp.min.js` autonome ;
- un interpréteur initialisé avec le noyau et les bibliothèques Lisp pures ;
- un système de fichiers virtuel pour `load` ;
- des fonctions web optionnelles : alerte, HTML, confettis, etc. ;
- un composant `<velisp-repl>` pour intégrer un interpréteur dans une page ;
- une documentation Zensical et un bac à sable.

## Essayer

Le [bac à sable](sandbox.md) permet d'exécuter du code AutoLISP directement
dans le navigateur.

## Intégrer

La page [Intégration](integration.md) explique comment construire le bundle,
créer un interpréteur, le placer dans un Web Worker et brancher les fonctions
web. Pour une page Zensical, le composant
[`<velisp-repl>`](embed.md) demande seulement un `<textarea>` et un script.

## Licence

Le fork reste distribué sous **GPL-3.0-or-later**. Voir le fichier `LICENSE`
du dépôt. Le code source complet est disponible sur
<https://github.com/cglacet/velisp>.
