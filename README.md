# George Research Watch — public edition

Research intelligence dashboard v0.4.1 for GitHub Pages. This repository contains only the audited static public release files.

`data.json` contains bibliographic metadata, canonical paper and PubPeer publication links, curated scholarly title translations, and explicitly approved original commentary. PubPeer comment counts, commenters, bodies, their translations, private notes, local data, databases and credentials are excluded.

All asset and data URLs are relative, so both a GitHub Pages project URL and a custom domain work. No backend or account connection is used.

The dashboard includes a paper overview, editorial research categories, publication-year distribution, author and journal counts, cards and an optional table, three language modes, search, filters and light/dark themes. Publication years come from Zotero bibliography; missing years remain unknown. Research categories are editorial, not a scientific quality assessment. Coauthors are each counted in the author chart.

JSON schema 2 adds only publication year, editorial category and a fixed list of public research/reading links. The public export still excludes all PubPeer comment data and private local translations. Original commentary appears only after explicit approval of its exact edition.

Deployment uses the manually dispatched Pages workflow. Publishing and custom domain configuration require separate approval. No custom domain is preconfigured.
