# Site d'Anatole Gallouët

https://agallouet.github.io/

## Quel fichier modifier ?

| Fichier | Contenu |
| --- | --- |
| `index.html` | Page d'accueil : présentation, publications, conférences |
| `cours.html` | Les cours |
| `files/` | Les PDF et la photo |
| `fancyui/` | Le style et le menu. **Ne pas modifier.** |

## Modifier le site depuis github.com

1. Ouvrir le fichier, puis cliquer sur le crayon en haut à droite.
2. Changer le texte.
3. Cliquer sur « Commit changes ». Le site est à jour quelques minutes plus tard.

Pour voir le résultat avant de publier : télécharger le dossier (« Code », puis
« Download ZIP »), modifier le fichier et l'ouvrir d'un double-clic.

## Ajouter un PDF

1. Ouvrir le dossier `files`, puis « Add file » et « Upload files ».
2. Faire un lien dans la page : `<a href="files/td1.pdf">TD 1</a>`

Éviter les espaces et les accents dans le nom du fichier. Respecter les
majuscules : `TD1.pdf` et `td1.pdf` sont deux fichiers différents.

## Rendre la page des cours visible

La page https://agallouet.github.io/cours.html contient des exemples. Aucun lien
n'y mène pour l'instant. Quand les vrais cours sont prêts :

1. Dans `cours.html`, remplacer les exemples et supprimer la ligne `noindex`.
2. Dans `index.html`, chercher `COURS` (deux endroits) et enlever `<!-- COURS :`
   et `-->` autour du lien.

## Ajouter un cours

Copier ce bloc dans `cours.html`, entre deux `</section>` et `<section>` :

```html
<section>
  <h2>Nom du cours</h2>
  <p>Licence 2, semestre 2.</p>

  <article>
    <p class="date">TD</p>
    <h3>Feuille 1</h3>
    <a href="files/td1.pdf">Sujet</a>
    <a href="files/td1-corrige.pdf">Corrigé</a>
  </article>
</section>
```

Le menu de gauche se met à jour tout seul : une ligne par titre `<h2>`.

## Écrire des formules

Les formules s'écrivent en LaTeX, directement dans la page :

```html
<p>Soit $f : \mathbb{R}^d \to \mathbb{R}$ une fonction convexe.</p>
$$W_2^2(\mu, \nu) = \min_{\gamma \in \Pi(\mu, \nu)} \int |x - y|^2 \, d\gamma(x, y)$$
```

- `$...$` dans une phrase, `$$...$$` pour une formule centrée.
- Écrire `\lt` au lieu de `<` : le navigateur prendrait `$a<b$` pour une balise.
- Une formule mal écrite s'affiche en rouge, le reste de la page marche.
- Pas de formule dans les titres `<h2>` : le menu ne sait pas les afficher.
- Pour un vrai signe dollar : `<span>$</span>`.

## Ajouter une publication ou une conférence

Copier un bloc `<article>` de `index.html` et changer le texte. La ligne
`<p class="date">` est facultative.

## Changer la photo

La photo existe en deux formats : `files/profile.webp`, plus léger, et
`files/profile.jpg` pour les vieux navigateurs. Pour la changer, remplacer
`files/profile.jpg`, puis dans `index.html` et `cours.html` supprimer la ligne
qui commence par `<source srcset="files/profile.webp"`. Sinon l'ancienne photo
reste affichée.

## En cas de problème

Si la page s'affiche mal, une balise est sans doute mal fermée : chaque
`<article>` doit avoir son `</article>`, chaque `<section>` son `</section>`.
Pour revenir en arrière, « History » montre toutes les anciennes versions du
fichier.
