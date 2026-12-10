# KidsDrops.lk website

A simple, mobile-friendly product catalogue website built from the supplied KidsDrops.lk brand images and 26 PDF catalogues. Customers can browse/search catalogue names, open a PDF, and contact the shop using WhatsApp.

## Open it on your computer

Double-click `index.html`. It works without installing anything. Keep the `catalogues` folder beside the page and do not rename files inside it.

## Publish free with GitHub Pages

This site is static: it does not need a server, database, paid AI service, or subscription. GitHub Pages can host it at a free `github.io` address. A custom `.lk` domain generally costs money.

1. Create or sign in to a GitHub account.
2. Create a new **public** repository, for example `kidsdrops-website`.
3. Upload all files and the `catalogues` folder from this website folder. Keep the same folder names.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.
6. Wait for GitHub Pages to publish, then open the website address shown on the Pages settings screen.

The PDFs and images are about 60 MB in total, so the first upload may take a little while. GitHub Pages provides free hosting subject to GitHub's current account and usage limits.

## Easy updates

To update a catalogue, replace its PDF in `catalogues` with a file of the same name, or update its display name in `app.js`. To change the WhatsApp number, search `index.html` for `94723949696` and replace it with the international number without `+` or spaces. The supplied artwork itself includes the printed number `072 394 9696`.

## What this free version includes

- Responsive website with KidsDrops.lk supplied banner and logo
- Search and category filters for all 26 supplied catalogues
- Catalogue PDF links and WhatsApp order links
- No customer account or checkout: orders are handled in WhatsApp

The attached project brief also describes AI writing, inventory editing, login/accounts, document uploads, databases, and automated social posting. Those require additional services and account setup; this simple static version does not claim to provide them.

