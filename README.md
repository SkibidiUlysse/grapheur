# ✦ Grapheur

**Un traceur de courbes mathematiques interactif, elegant et zero-dependance.**

> Tapez une fonction, voyez-la prendre vie. C'est aussi simple que ca.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

---

## Fonctionnalites

- **Parseur d'expressions robuste** — supporte la notation mathematique naturelle : `2x+1`, `3cos(2x)`, `sinx`, `x^2`, `ln(x)`, `sqrt(x)`...
- **Multiplication implicite** — `2x`, `3sin(x)`, `x(x+1)` fonctionnent directement
- **6 themes visuels** — Sombre, Clair, Ocean, Foret, Rose, et un theme **Hatsune Miku** avec chibi en fond
- **Mode RGB** — animation de couleurs arc-en-ciel sur les courbes et la grille
- **Zoom & Pan** — molette, clic-glisser, ou boutons +/- pour trackpad
- **Fonctions multiples** — superposez autant de courbes que vous voulez
- **Un seul fichier** — `index.html`, rien a installer, rien a build

## Utilisation

```
Ouvrez index.html dans votre navigateur. C'est tout.
```

Ou deployez sur GitHub Pages pour un acces en ligne.

### Expressions supportees

| Syntaxe | Resultat |
|---------|----------|
| `x^2` | x au carre |
| `2x+1` | droite |
| `sin(x)` ou `sinx` | sinus |
| `3cos(2x)` | cosinus avec amplitude et frequence |
| `sqrt(x)` | racine carree |
| `ln(x)` | logarithme naturel |
| `abs(x)` | valeur absolue |
| `e^x` | exponentielle |

## Themes

| Sombre | Ocean | Miku |
|--------|-------|------|
| Theme par defaut, sombre et sobre | Bleu profond, ambiance marine | Bleu nuit avec accents teal/rose + chibi Miku en watermark |

## Stack technique

Pur **HTML5 Canvas** + **JavaScript vanilla**. Pas de framework, pas de librairie, pas de bundler. Un fichier, ~850 lignes, qui fait tout :

- Parsing d'expressions mathematiques avec gestion des precedences
- Rendu canvas haute resolution (DPI-aware)
- Systeme de themes via CSS custom properties
- Detection de discontinuites (asymptotes de `tan(x)` par ex.)

---

*Fait avec du code et du cafe.*
