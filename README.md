# Jose Romualdo M. Bibera

Personal site, published with GitHub Pages from this repository.

There is no build step. Pages serves the files as they are.

- `index.html` is the page: a short intro, About, Projects, and Contact.
- `styles.css` is the layout and the colors.
- `.nojekyll` tells GitHub Pages to skip Jekyll and publish the files directly.

Light and dark colors follow the device setting (`prefers-color-scheme`). Change your system theme to see the other one.

Project descriptions are shortened from each repository's README. `OnlyThreads_CPU_Scheduling_Simulator` is left off on purpose: it is an unfinished school project.

To preview locally, from this folder:

```sh
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765`. Opening `index.html` directly also works.

Vim swap files (`*.swp`) are gitignored. Do not commit them.
