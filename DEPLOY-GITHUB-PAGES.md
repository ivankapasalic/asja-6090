# Publish to GitHub Pages

Use the supplied static ZIP, or regenerate it from the managed project with Bun:

```sh
bun install --frozen-lockfile
bun run build:static
```

The generated site is in `packages/web/dist-static/`. The static download includes only the compiled site and public assets, not project secrets or a server.

## Deploy automatically with GitHub Actions

1. In the GitHub repository, open **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**. A repository admin only needs to do this once.
2. Push changes to `main`. The **Deploy static site to GitHub Pages** workflow builds the Bun project and publishes only `packages/web/dist-static/`. Commit the source and public assets, not regenerated build files.
3. For the first deployment after switching the source, open **Actions → Deploy static site to GitHub Pages → Run workflow**, select `main`, and run it. The deployment job reports the Pages URL.

This workflow does not change the custom domain. Manage any custom domain separately under **Settings → Pages**.

The contact form opens a draft in the visitor’s default email app; it does not send or collect messages. If no email app is configured, visitors can use the displayed institutional email address.

## Update the site

- Profile, books, and contact form: `packages/web/src/web/pages/index.tsx`.
- Article records, DOI links, and academic email: `packages/web/src/web/pages/profile-data.ts`.
- English and Croatian text: `packages/web/src/web/pages/profile-copy.ts`. English is the default on a first visit; the browser remembers the last selection.
- Styling: `packages/web/src/web/styles.css`. Fonts and licenses: `packages/web/public/fonts/`.
- The Croatian book is listed as 2022 in the Croatian National Bibliography (some city library catalogs list 2021). The Mosby textbook is a teaching reference in the School’s course materials and is not attributed to Prof. Čelebić as an author. Metrics are the supplied profile figures, not live counters.
