# NanoDev Portfolio

Static Arabic-first portfolio with an English view. No backend, build system, or third-party scripts. Cairo and Montserrat are self-hosted; the SIL Open Font License files are included. App links lead to the existing product pages, not the privacy documents.

## GitHub Pages

1. Create a new public repository named `nanodevco-art.github.io` under the GitHub account `nanodevco-art`. Confirm it does not already exist when signed in before creating anything; never overwrite an existing repository.
2. Upload the contents of this folder to `main`.
3. Select **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root)** and save. The expected URL is https://nanodevco-art.github.io/.
4. After deployment, open the live link in a signed-out browser and test all app links.

GitHub guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Add an app

Copy an existing `article.app` in `index.html`. Update both language labels and descriptions. Set the Arabic address in `href` and `data-ar-url`, and the English address in `data-en-url` (these can be the same if there is only one page). Add a unique data-app value and set its gallery art colors in the page CSS. Test both links before publishing.

For a local preview, open `index.html` in a browser.


Gallery screenshots in media/ are resized from the existing official app product pages. Minhaj uses Arabic captures on both versions.
