# kuzei.dev

Kuzei’s static marketing website, featuring Avturas. Plain HTML and one small, shared CSS file; no build tools, JavaScript, cookies or external fonts.

## Pages

- `index.html`: studio introduction and Avturas capabilities, based on the first-release implementation in `../saas`.
- `privacy.html`: website privacy notice, including hosting logs and external links.
- `cookies.html`: cookie and browser-storage policy for this static website.
- `terms.html`: website terms, separate from Avturas subscription terms.

## Preview

From this directory, run `python3 -m http.server 8000`, then open http://localhost:8000. All links to local pages and assets are relative, so a file preview also works. There is no dependency installation or build step.

## Hosting

The existing `CNAME` (`kuzei.dev`) and GitHub repository configuration are preserved. These edits are local; no deployment, push or hosting migration was performed.

## Before publication

The policy pages are explicitly marked as drafts because the repositories do not establish Kuzei’s legal operator, postal address or a verified privacy contact. Confirm and add those details, then remove the draft notices. Verify hosting/provider arrangements, retention, applicable legal grounds and international-transfer details with the operator before treating the notices as final. The Avturas business details in `../saas` have not been assumed to belong to Kuzei.

The product CTA points to the established public Avturas domain, https://avturas.com. No app domain or product prices are guessed. Product account, billing and research-data policies belong to Avturas; these pages do not replace them.

## Policy references

- [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)
- [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
- [KVKK obligation to inform (Article 10)](https://www.kvkk.gov.tr/Icerik/6641/Obligation-to-inform)
- [KVKK law, including data-subject rights (Article 11)](https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law)

If analytics, embeds, forms or tracking are added, update the notices and implement any required consent before loading optional tracking. This version includes no tracking or consent storage.
