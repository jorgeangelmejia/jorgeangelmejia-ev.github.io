# Editorial system — jorgeangelmejia-ev.github.io

Owner: Jorge Ángel Mejía Hernández — international real estate advisor, market intelligence and business development.
Goal: organically attract qualified buyers for Tulum / Riviera Maya property through SEO (Google), GEO (AI assistants citing the site) and AEO (direct answers).

## Priority audiences (rotate one per article)
1. Minneapolis–St. Paul: winter second home, direct MSP flights, family use + rental offset.
2. Chicago / North Shore: winter escape, ORD direct flights, design-led villas, branded residences.
3. Canadians (Toronto, Vancouver, Calgary, Montreal): snowbird ownership, CAD→MXN transfers, fideicomiso, rental income and tax questions to raise with advisors.
4. Americans and Canadians working in the Cayman Islands: Caribbean-literate professionals, second coast, beachfront value vs Cayman, asset diversification.
5. Global lifestyle buyers (Mykonos, Ibiza, Miami, Tulum crossover): beachfront estates, Hotel Zone, Casa Carolina / Casa Chic.

## Pillars (rotate)
Market intelligence · Buying well (legal, FX, fideicomiso, costs) · Neighbourhood guides (Aldea Zamá, La Veleta, Región 15, Hotel Zone, Tankah, Akumal) · Branded residences · Wellness real estate · For sellers · Property spotlights (only listings in articles.py LISTINGS, after checking authority, availability and price). · Business development and leadership.

## Brand identity (since 2026-12-28)
- Jorge no longer works with Engel & Völkers. Publish only under his own name: "Jorge Ángel Mejía · International Real Estate Advisor", Tulum, Quintana Roo. No E&V logos, colours named as E&V, office address, network claims, Private Office, GG magazine or "independently owned and operated" disclaimer.
- Contact: topdog213@gmail.com, WhatsApp https://wa.me/message/A6LXEFOC6VP3D1, the Jotform form. Privacy notice: /privacidad/ (Jorge is the data controller).
- Canonical site: https://jorgeangelmejia.github.io/jorgeangelmejia-ev.github.io/ (repository jorgeangelmejia/jorgeangelmejia-ev.github.io).
- Mention E&V only as a past employer when a historical fact requires it.
- Hand-written pages that the generator must keep (copied unchanged and listed) go in `_build/editorial_meta.json` under "standalone".

## 2027 authority standard
- Group the existing library into six buyer/partner decision topics on the homepage; do not generate one page per prompt variant.
- Publish original analysis, evidence and dated sources across an owned page and coordinated LinkedIn formats. Attribute case studies accurately; obtain consent before using identifiable client information.
- Use the canonical project URL, consistent author identity and relevant internal links. Structured data describes visible content; it does not guarantee AI citation. Maintain llms.txt only as an optional index.
- Use a neutral professional descriptor, not an unverified employer, licensing or independent-business status. Preserve documented historical employer affiliations as historical facts.
- Confirm publishing permission and property facts; never promise returns or infer citizenship through purchase.
- Before running deploy.sh, reconcile standalone public content and manually changed inventory with the generator; do not overwrite them blindly.

## NEXUS-5 | TIKKUN rotation (one per article, never the same twice in a row)
- N — Narrative shift: reframe Tulum/Riviera Maya from hype to governed opportunity (planning status, PDU, title, permits).
- E — Evidence stack: data pieces (prices per m², rental data, market reports) with named, dated sources.
- X — Cross-border nodes: written for one feeder market (MSP, Chicago, Canada, Cayman, Mykonos/Ibiza/Miami) or professional partner.
- U — Utility assets: checklists, buyer guides, due-diligence briefs the reader can act on.
- S — Signal amplification: synthesis of recent articles + one clear CTA (the form), built for LinkedIn sharing.
TIKKUN = trust repair: document better than others promise. No hype, no invented scarcity, due diligence on every project named.
Log format: date · slug · audience · pillar (N/E/X/U/S).

## Rules for every article
- Title answers a real search question a person from the target audience would type (e.g. "Can Canadians own beachfront property in Tulum?").
- First paragraph gives the direct answer in 2–3 sentences (AEO).
- 600–1,100 words, H2 subheadings phrased as questions where natural, one pull quote, 2–4 FAQ entries (FAQPage schema is generated from `faq`).
- Facts verified by web search at writing time; name the source in the text (e.g. "according to SECTUR", "per the Global Wellness Institute"). Never invent figures, quotes, flights or laws. If unsure, leave it out.
- No legal or tax advice: say "confirm with a Mexican notary / your tax advisor".
- Mention one relevant listing from LISTINGS where it fits naturally, never more than one.
- Voice: Jorge's — measured, evidence-led, advisory, no hype, no exclamation marks.
- English. Slugs: lowercase-hyphenated, include the place keyword.
- Do not repeat a topic already in ARTICLES; check titles first.

## Where to edit what (the build regenerates everything else)
- Articles and listings: `_build/articles.py`.
- Homepage text, metadata, schema and buyer FAQ: `_build/templates/home.html` (`[[CARDS]]`, `[[PCARDS]]` and `[[FORM:placement]]` are filled by the build).
- llms.txt header, profile and notes: `_build/templates/llms.txt` (article and property lists are generated).
- editorial-index.json owner, LinkedIn publications and external articles: `_build/editorial_meta.json` (the article list is generated).
- Spanish page and robots.txt: `_build/static/` (copied as-is; contact links get tagged).
- Never edit the published files at the repo root directly: `sh _build/deploy.sh` overwrites them.

## Lead attribution
- Every contact-form link carries `?source=<page>&placement=<spot>`: source is `home`, `es`, `article-<slug>` or `property-<slug>`; placement is nav, hero, cta, footer, brochure, offmarket or page.
- LinkedIn links use source `linkedin-<slug>` for the form and `?utm_source=linkedin&utm_medium=social&utm_campaign=<slug>` for the article URL.
- JotForm needs hidden fields named `source` and `placement` to record these.

## Log
(Scheduled runs append one line per article: date · slug · audience · pillar · NEXUS-5 letter.)
- 2026-11-16 · minneapolis-to-tulum-flights-second-home · Minneapolis · X (Buying well)
- 2026-11-22 · chicago-buyers-tulum-neighbourhood-guide · Chicago · N (Neighbourhood guide)
- 2026-11-29 · canadian-buyers-tulum-direct-flights-2026 · Canadians · E (Market intelligence)
- 2026-11-29 · tulum-real-estate-economy-marketing-sales · Cayman-based North Americans · S (Market intelligence)
- 2026-12-07 · tulum-beachfront-buying-guide-ibiza-mykonos-miami-buyers · Global lifestyle buyers · U (Buying well)
- 2026-12-13 · minneapolis-winter-wellness-home-tulum · Minneapolis · X (Wellness real estate)
- 2026-12-28 · chicago-buyers-branded-residence-or-private-villa-riviera-maya · Chicago · X (Branded residences)
- 2026-12-31 · canadians-renting-out-tulum-condo-taxes-cra · Canadians · U (Buying well)
