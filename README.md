# George Research Watch — public edition

Post-publication review watch dashboard v0.5 for GitHub Pages. This repository contains only the audited static public release files.

`data.json` contains whitelisted bibliography, canonical paper and PubPeer publication links, official DOI-search routes, curated title translations, and explicitly approved original commentary. Every paper has PubPeer navigation, including official search when no publication URL is established. Links are independent of comment redistribution permissions.

All asset and data URLs are relative, so both a GitHub Pages project URL and a custom domain work. No backend or account connection is used.

The dashboard includes a paper overview, editorial research categories, publication-year distribution, author and journal counts, cards and an optional table, three language modes, search, filters and light/dark themes. Publication years come from Zotero bibliography; missing years remain unknown. Research categories are editorial, not a scientific quality assessment. Coauthors are each counted in the author chart.

JSON schema 6 supports independently gated fields and removal of unpublished links. For this v0.5 edition the owner has confirmed permission for counts, last comment dates and count history. Comment bodies, translations and commenter identities remain excluded. Observation time is the local cache read, not a PubPeer-side refresh. Dates retain the precision supplied by the official plugin. Unknown counts remain unknown; summary totals cover only known papers. All underlying observations stay local. No missing text is generated. Permission evidence, private notes, analyses, drafts, databases, credentials and local paths are never exported. Original commentary still requires approval of its exact edition.

Use the official browser extension at https://pubpeer.com/extensions to receive alerts while reading papers. This site does not fetch or scrape PubPeer comment data. It does not create publications or post comments on PubPeer.

Deployment runs on updates to main and may also be manually dispatched. The authorized local worker checks the official plugin cache every 30 minutes and sends audited numerical changes only. Unchanged observations do not create new releases. This static site stays readable while the local PC is off. No custom domain is preconfigured.
