# The 30-Day Entity Launch Checklist (Quimbleshaw Framework)

Official Entity Home: <https://quimbleshaw.io/>
Author: Mike Lovatt (<https://www.mikelovatt.com/>) · Publisher: M & B Marketing (<https://www.mandbmarketing.com/>)

## Week 1: Anchor and Define

- [ ] **Lock parent anchors:** Confirm exact spelling of your `Person` anchor and `Organization` anchor (matching your verified Google Business Profile). Fix any bio contradictions ("fact drift") across existing profiles.
- [ ] **Secure a clean domain:** Prefer exact-match `.com`, or clean global `.org`, `.io`, or `.ai`. Avoid spam-heavy TLDs (`.xyz`, `.top`, `.click`).
- [ ] **Launch the 5-page Entity Home:** Deploy a fast static site (`/`, `/about/`, `/[product-or-book]/`, `/framework/`, `/press/`). Enforce one canonical host (HTTPS + apex or `www`, never both). Put plain-English triples in paragraph one.
- [ ] **Deploy the connected JSON-LD `@graph`:** Wire `#website`, `#concept`, `#person`, `#publisher`, and your primary work (`#book` or `#software`) with stable `@id` references.
- [ ] **Index first, vouch second:** Submit your sitemap in Google Search Console and verify indexing of all core URLs before publishing on third-party catalogues. Then link to the Entity Home from your existing personal and company sites.

## Week 2: Mint Hard Identifiers (Corroborate)

- [ ] **Claim ORCID:** Register an ORCID ID and link both your personal Entity Home and your new domain.
- [ ] **Publish a verifiable primary work:** Release a legitimate book on Google Play Books and Amazon KDP (ASIN + ISBN), or a software/dataset release with `CITATION.cff`. Always cite the Entity Home as the official website.
- [ ] **Mint DOIs:** Deposit a concise 3 to 5 page methodology whitepaper on Zenodo (DOI #1). Connect your public GitHub repository with `CITATION.cff` to Zenodo and publish release `v1.0.0` (DOI #2). Optionally deposit a companion diagram or glossary on Figshare referencing DOI #1 (DOI #3).
- [ ] **Seed secondary catalogues:** Add your ISBN/records to Goodreads and Open Library with your Entity Home set as the official website.

## Week 3: Close the Loop and Contextualise

- [ ] **Update your Entity Home `@graph`:** Add every live identifier (`isbn`, ASIN, DOIs, ORCID) and third-party URL into `sameAs` and `identifier`.
- [ ] **Lock the topical neighbourhood:** Verify that your Entity Home, book metadata, whitepaper, and repository consistently pair your entity with its exact entity type and the same 3 to 5 established Knowledge Graph concepts (`about` and `mentions` with Wikidata QIDs).
- [ ] **Run the Visual and Local play:** Embed IPTC metadata (Creator, Credit Line, Title, Source URL, Licence) into key visuals. Keep raw image files outside stripping pipelines (in Astro, place them in `/public/images/` and use standard `<img>` tags). Upload to Google Business Profile, Flickr, Pinterest, and Amazon Author Central.
- [ ] **Distribute one entity-corroboration press release:** Lead paragraph one with plain-English triples, hard identifiers, and links to your Entity Home and author Entity Home.

## Week 4: Confirm and Monitor

- [ ] **Trigger public catalysts:** Publish a short YouTube introduction on your established channel (Entity Home URL on line 1), syndicate a genuine online launch event with identical metadata across Eventbrite, Luma, LinkedIn Events, AllEvents.in, and GBP, and record a real podcast episode.
- [ ] **Drive authentic navigational searches:** Share the launch with real peers, readers, or subscribers so genuine users search the entity name and click straight through to the Entity Home.
- [ ] **Monitor external indicators:** Check the Google Knowledge Graph Search API for a returned `kgmid` and clean `@type` (ignoring `resultScore`), inspect Brand SERP structure (sitelinks, Knowledge Panel, book links), and verify your Entity Home holds position #1 above third-party catalogues.
