# George Research Watch — public edition

Post-publication review watch dashboard v0.4.2 for GitHub Pages. This repository contains only the audited static public release files.

`data.json` contains whitelisted bibliography, canonical paper and PubPeer publication links, official DOI-search routes, curated title translations, and explicitly approved original commentary. Every paper has PubPeer navigation, including official search when no publication URL is established. Links are independent of comment redistribution permissions.

All asset and data URLs are relative, so both a GitHub Pages project URL and a custom domain work. No backend or account connection is used.

The dashboard includes a paper overview, editorial research categories, publication-year distribution, author and journal counts, cards and an optional table, three language modes, search, filters and light/dark themes. Publication years come from Zotero bibliography; missing years remain unknown. Research categories are editorial, not a scientific quality assessment. Coauthors are each counted in the author chart.

JSON schema 3 adds official DOI search. All PubPeer comment redistribution gates are disabled by default, and the JSON then contains no pubpeer_data key. Counts, history, supplied public comment text, translations and display names may be included only within explicit, recorded, DOI-scoped, unexpired permissions. No missing text is generated. Permission evidence, private notes, analyses, drafts, databases, credentials and local paths are never exported. Original commentary still requires approval of its exact edition.

Use the official browser extension at https://pubpeer.com/extensions to receive alerts while reading papers. This site does not fetch or scrape PubPeer comment data. It does not create publications or post comments on PubPeer.

Deployment uses the manually dispatched Pages workflow. Publishing and custom domain configuration require separate approval. No custom domain is preconfigured.
