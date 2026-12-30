# AziMedica

A single-page company website for pathology and scientific research support.

Run `npm ci` and `npm run build` to generate the static site in `dist/`. Use
`npm run dev` for local editing and `npm run preview` to check the build.

The homepage content is in `index.html`, the design is in `styles.css`, and the
decorative illustration is in `assets/`. The locally hosted Latin variable fonts
and their licenses in `assets/fonts/` come from the locked Fontsource packages.

GitHub Pages serves the root of `main` directly at
https://azadehasghari-ux.github.io/Azimedica/ without a build step.
The root 404.html redirects to that project path. The Vite build uses
public/404.html for hosting at a domain root.
