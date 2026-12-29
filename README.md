# kuzei.dev

Kuzei’s static marketing website. Plain HTML and CSS; no build tools, JavaScript, cookies or external fonts.

## Pages

- `index.html`: Kuzei product page, with pricing, FAQ and contact details. Its styles are inline.
- `privacy.html`, `cookies.html`, `terms.html`: policy pages, styled by `styles.css`.

## Preview

From this directory, run `python3 -m http.server 8000`, then open http://localhost:8000. All links to local pages and assets are relative, so a file preview also works. There is no dependency installation or build step.

## Hosting

The existing `CNAME` (`kuzei.dev`) and GitHub repository configuration are preserved. These edits are local; no deployment, push or hosting migration was performed.

## Policy references

- [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)
- [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
- [KVKK obligation to inform (Article 10)](https://www.kvkk.gov.tr/Icerik/6641/Obligation-to-inform)
- [KVKK law, including data-subject rights (Article 11)](https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law)

If analytics, embeds, forms or tracking are added, update the notices and implement any required consent before loading optional tracking. This version includes no tracking or consent storage.
