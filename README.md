# Quimbleshaw

**Official Entity Home:** [https://quimbleshaw.io](https://quimbleshaw.io)

**Quimbleshaw** is a five-stage, entity-first Search Engine Optimisation framework created by [Mike Lovatt](https://www.mikelovatt.com/) and documented in his book *Quimbleshaw: A Framework for Ranking Unknown Things in Google*, published by [M & B Marketing](https://www.mandbmarketing.com/) (M & B Marketing SARL).

Built around the **Google Knowledge Graph**, **Information Retrieval**, **Structured Data (JSON-LD)**, and **Search Engine Optimisation**, this repository provides the companion reference artefacts for implementing an Entity Home and closing the corroboration loop:

- **Connected JSON-LD `@graph` templates** (`schema/`)
- **Structured Entity SEO Glossary dataset** (`glossary/`)
- **30-Day Entity Launch Checklist** (`checklists/`)
- **Citation metadata** (`CITATION.cff`) for academic indexing and Zenodo archival

## The Five-Stage Quimbleshaw Framework

1. **Anchor (Borrow Existing Trust):** Attach the unknown concept to verified parent `Person` and `Organization` nodes Google already trusts, with strict naming consistency.
2. **Define (Build the Entity Home):** Publish a fast, focused Entity Home stating plain-English triples (`Subject -> Predicate -> Object`) and a connected JSON-LD `@graph` using stable `@id` references.
3. **Corroborate (Build a Web of Agreement):** Confirm identical triples across independent high-trust vertical graphs (Book, Academic/DOI, Local/GBP, Visual/IPTC), each pointing back to the Entity Home.
4. **Contextualise (Engineer the Topical Neighbourhood):** Pair the entity consistently with its entity type and 3 to 5 established Knowledge Graph concepts across prose and schema (`about` / `mentions`).
5. **Confirm (Close the Loop with User Signals):** Use genuine real-world catalysts (YouTube, syndicated launch events, podcast episodes) to drive authentic navigational searches straight to the Entity Home.

## Repository Contents

- `schema/entity-home-graph.jsonld`: Copy-paste reusable JSON-LD `@graph` template for a new Entity Home (`WebSite`, `DefinedTerm`, `Person`, `Organization`, `Book`).
- `schema/quimbleshaw-reference.jsonld`: Reference `@graph` used on `https://quimbleshaw.io/`.
- `glossary/entity-seo-glossary.csv`: Compact Entity SEO glossary in CSV format (suitable for dataset reuse and Figshare/Zenodo citation).
- `glossary/entity-seo-glossary.json`: Same glossary in structured JSON format.
- `checklists/30-day-entity-launch-checklist.md`: Week-by-week operational checklist for launching a new entity.
- `CITATION.cff`: Standard Citation File Format (CFF 1.2.0) metadata.

## Official Links

- **Entity Home:** <https://quimbleshaw.io/>
- **Framework Overview:** <https://quimbleshaw.io/framework/>
- **Companion Book:** <https://quimbleshaw.io/book/>
- **Author (Mike Lovatt):** <https://www.mikelovatt.com/> (`@id`: `https://www.mikelovatt.com/about/#person`)
- **Publisher (M & B Marketing SARL):** <https://www.mandbmarketing.com/> (`@id`: `https://www.mandbmarketing.com/#organization`)

## Scope Note

The Quimbleshaw Framework applies to entity and navigational queries (brands, products, books, people, software, and named methodologies). For generic, non-entity commercial queries, traditional link authority, content depth, and site quality remain primary ranking factors.

## Licence

MIT Licence. See `LICENSE`.
