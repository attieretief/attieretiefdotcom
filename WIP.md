# WIP — claude/about-and-indexing

Branch for the 2026-12-06 public-footprint audit: attieretief.com isn't indexed, and "Attie Retief"
searches drown in other Retiefs. Attie decided to link his business and writing identities on one hub.
**Draft PR only — nothing merged or deployed.** Delete this file in the PR that merges the branch.

## Decided
- New `/about/` page (first person, matches the home-page voice) tying three roles together: founder
  and director of Linc Communications (Pty) Ltd; independent theologian and writer; composer. Plus a
  Publications section (Sophia article, DOI, ORCID) and an Elsewhere row.
- Home grid stays at ten cards (locked decision); About is reached from the footer line instead.
- One entity across pages: `Person` `@id https://attieretief.com/#person`, Linc
  `@id https://attieretief.com/#linc`, article `@id` = its DOI URL. Home, about and research all use them.
- `jobTitle` = "Founder and Director" (linc.co.za/about-us lists exactly that, and lists two founders), so
  prose keeps "co-founded".
- Article title casing is "Case against" — confirmed against Crossref 2026-12-07. Fixed on home/research.
- LinkedIn: kept the existing `in/attieretief` URL (already in the repo and CLAUDE.md) instead of a
  placeholder — **Attie to confirm** it is the right profile.
- Genealogy pages (95) lack canonical/OG and have a few duplicate titles; they are Astro output from
  another repo, so **not hand-edited here** — fix in the genealogy source.
- Sitemap now lists the 70 poem pages too; genealogy person pages deliberately left out pending Attie's call.

## Open
- Wording of the About lede ("same habit of mind…") is drafted, not Attie's — approve or rewrite.
- `music/index.html` carries `noindex` since it was created; unclear whether deliberate.
- `feed.json` still has the old "Case Against" title; the feed workflow regenerates it on merge.
