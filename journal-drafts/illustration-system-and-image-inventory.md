# Journal illustration system

**Status:** Implemented on the review branch; not yet published to the live site.  
**Scope:** 43 currently published journal entries.

## Art direction

The journal now uses original, article-specific vector illustrations rather than repeatedly reusing a small set of category thumbnails.

- Canvas: 1536 × 864 (16:9).
- Format: SVG, scalable without raster blur.
- Palette: charcoal and slate foundations, restrained amber highlights, muted teal, warm off-white.
- Composition: one primary subject and a small number of supporting elements.
- No embedded article titles, logos, hostnames, addresses, IPs, credentials or operational identifiers.
- Each image has descriptive alternative text in both the index card and article page.
- The same per-article asset is used by the journal index and its article page.

## Evidence preservation

Decorative lead illustrations were replaced. Existing source-rendered diagrams and evidentiary figures were retained. The ROMULUS article now has a separate editorial illustration above its existing sanitized architecture/acceptance diagram. The disaster recovery article, which previously had no article-body lead image, now has one.

## File naming

Assets live under `assets/images/journal/` and use the matching article slug, for example:

`assets/images/journal/building-a-pre-production-engineering-sandbox.svg`

## Review and publication gates

- Confirm the images render at desktop and mobile widths.
- Confirm SVGs remain lightweight and load without broken references.
- Review each image for subject accuracy and visual differentiation.
- Check article and index alt text.
- Verify existing evidence diagrams remain unchanged.
- Keep the image set on the review branch until the journal article audit and draft review are complete.

## Future entries

New articles should receive a dedicated illustration only after their content is finalized. The WAF runtime modernization draft is retained under `journal-drafts/` pending reconciliation of the January 1 production observation. AI-assisted security validation is now an addendum to the existing engineering-planning article, not a standalone draft. ROMULUS is already represented by the published pre-production sandbox article and must not be duplicated.
