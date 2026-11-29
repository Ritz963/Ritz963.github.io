# Ritvik Thakur — Portfolio

A Next.js portfolio, statically exported for GitHub Pages. The home page is a single screen: name and bio on the left, and Work / Experience / About tabs on the right.

## Development

```sh
npm ci
npm run dev
```

## Production

```sh
npm run build
python3 -m http.server 3000 --directory out
```

The build writes `out/`. All routes use trailing slashes so project URLs work on a static server, including direct visits and refreshes. No server APIs or environment variables are required. Contact links use LinkedIn and GitHub.

## Editing

- Home page (left column): `src/app/page.tsx`
- Tabs, education and skills: `src/components/HomeIndex.tsx`
- Projects: `src/lib/projects.ts`
- Work experience: `src/lib/experience.ts`
- Case studies: `src/app/apps/*/page.mdx`
- Styles: `src/app/globals.css`
- Dot field: `src/components/DotField.tsx`

## Deployment

GitHub Pages must use **GitHub Actions** as its source. Pushes to `main` build and deploy the exported site. Pull requests build without deploying. The workflow can also be run manually. The site lives at https://ritz963.github.io/.

## Design

Inter for text, with a self-hosted Newsreader for headings (license in `public/fonts/`). Light and dark themes follow the system setting, and motion is turned off under `prefers-reduced-motion`.
