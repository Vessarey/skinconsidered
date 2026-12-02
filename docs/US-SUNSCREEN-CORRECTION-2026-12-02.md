# U.S. sunscreen label correction — December 2, 2026

## Scope and evidence

Four existing files are corrected or updated: the bemotrizinol dispatch, bemotrizinol ingredient file, general sunscreen file and imported-sunscreen trend. The June 9 FDA announcement date remains; December 2 entries distinguish new information from corrected blanket statements. The import trend changes from grade B to Context: its sources provide regulatory and purchasing context, not comparative human evidence for imported-product superiority. Other grades do not rate brands.

- FDA June 9 announcement and current sunscreen Q&A: monograph permission is distinct from individual product approval. The Q&A dates OTC000039 to June 10.
- FDA final order OTC000039, indexed primary text of page 12, sections V–VI: stated effective date August 9 subject to dispute provision; 18 months of exclusivity scoped to DSM and relevant licensees, assignees or successors. The PDF was not directly requested; previously reported source-access restrictions remain in force.
- DailyMed SPL XML and public label pages: exact U.S. NDCs 82046-143 (Anthelios), 84803-116 (Unblock), 84803-117 (Fave). All three public pages answered HTTP 200. XML active strengths and marketing-start fields were reconciled independently; percentages are grams per 100 mL equivalents. Anthelios: BEMT 2%, avobenzone 3%, homosalate 11%, octisalate 5%, octocrylene 6%; recorded start October 20. Unblock: BEMT 3%, octocrylene 6%, zinc oxide 10%; August 9. Fave: BEMT 5%, avobenzone 3%, octisalate 5%; September 1.
- Exact La Roche-Posay U.S. Anthelios product listing: matching active percentages and commercial product offer. Not proof of stock, fulfillment, comparative efficacy or FDA product approval. Commercial source registered as Manufacturer. No overseas Anthelios or Australian Fave Fluid formula substituted.

Source links are embedded in the affected files. No stock, checkout, product testing or brand superiority verified. Anthelios directions call for a water-resistant sunscreen when swimming or sweating.

## Verification and release boundary

- Active operator baseline: a19a189 on routine/2026-12-02, preserved.
- Isolated release baseline: origin/main 166b240c71f04e1846d67843a34327728d3a1b54, verified remotely.
- Required content audit, lint, typecheck and production build pass on both the operator correction and isolated release.
- 63 non-browser regression tests pass on the isolated release. The five legacy routine-preview tests require a localhost canonical build; their first run without a server failed on connection setup. The dedicated browser checks below exercise the production-origin build instead.
- Chrome checks at 1280 and 375 pixels: sunscreen search result links followed by keyboard into all four affected files; one H1, dated notes, citations, canonical URLs, original/modified article schema dates, correction archive, commercial-source coverage, no horizontal overflow or uncaught browser errors. Screenshots inspected. Long source dates now wrap.
- DailyMed exact-label reconciliation passes for NDC, active concentrations and recorded marketing dates. RSS/sitemap checks confirm existing dispatch discovery and exclusion of held stories.
- Full audit:links was not run because it retries blocked requests and would revisit excluded source paths. New label URLs were checked once; manufacturer and FDA HTML sources were reviewed; indexed official order text supported sections V–VI.
- No newsletter, edition, analytics, credential, account or provider changes. No unrelated unpublished stories included. Production verification is pending the normal GitHub/Vercel release; local checks alone do not establish publication.
- npm ci/audit also reports existing dependency vulnerabilities (including critical next/cross-spawn and high zod). Package manifests and lockfile are unchanged by this editorial correction; dependency remediation remains separate work.

Rollback: revert the isolated correction commit through GitHub/Vercel, or restore the prior production deployment associated with 166b240. Never reset the operator branch or publish its held ancestors.

