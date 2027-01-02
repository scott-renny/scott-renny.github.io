# Journal image system and inventory

**Status:** Restored on branch `restore-approved-journal-photography-2027-01-02`; awaiting review and merge.  
**Scope:** All 43 currently published journal entries.

## Decision

The 43 flat-vector SVG illustrations introduced in PR #19 did not match the established photographic/editorial image direction visible in the journal. They have been removed from the replacement branch and the journal has been restored to the image references used immediately before that change.

This is a restoration of the previously established visual language, not a new image-generation project.

## Implementation

- Restored all 43 journal index thumbnails to their original image references and alt text.
- Restored each article's original lead figure, caption, and image reference where one existed.
- Removed the added decorative lead figure from the disaster-recovery article, which did not previously have one.
- Preserved source-rendered technical diagrams and evidence figures, including the pre-production sandbox acceptance diagram.
- Retained the existing photographic/editorial assets, including the workstation, hardware-authentication and infrastructure imagery, and the dedicated sandbox diagram.
- Deleted all 43 rejected `assets/images/journal/*.svg` files from the restoration branch.
- No article body text, dates, URLs, or technical evidence was intentionally changed in this correction.

## Visual direction

Continue using the established photographic/editorial assets already present in `assets/images/`: realistic technology environments, natural materials and lighting, warm restrained tones, and minimal supporting graphics. Use actual project evidence when it adds value. Avoid generic flat-vector scenes, synthetic dashboard mockups, decorative pseudo-architecture, and repetitive generated artwork.

## Quality checks

- 43/43 index rows point to the original pre-change image references.
- All article lead figures were restored from the pre-change article versions; the disaster-recovery article has no invented lead image.
- No index thumbnail references `assets/images/journal/*.svg`.
- No article lead figure references `assets/images/journal/*.svg`.
- All 43 rejected SVG assets are removed from the branch.
- Existing source-rendered/evidentiary diagrams remain in place.
- Browser-level review should confirm the deployed page after merge.

## Future additions

Only add new imagery when it improves the specific article. Prefer genuine, sanitized project photographs or existing editorial assets. If a new image is required, create it as a website asset through the normal repository workflow and review it in context before publishing. Do not generate a separate decorative image for every article merely to achieve uniqueness.
