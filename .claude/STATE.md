# project-central — Resume State

**Last updated:** 2026-10-28 (Claude) — Audit pass complete, verified, uncommitted. Different
shape from the other 11 portfolio repos: this is the index/landing repo, not a QA-documentation
artifact, so the standard two-pass treatment was scoped down to what actually applies here.

## What this repo is
`README.md` (the only pushed file), `learning.md` + `memory.md` (both gitignored, local-only
working notes — confirmed via `.gitignore`, left untouched), `.gitignore`. No docs/, automation/,
or Mermaid diagrams. This repo's own risk category is staleness relative to the 11 repos it
indexes and summarizes — matching the standing "sync project-central whenever a linked repo
changes" memory rule.

## Pass 1: evidence-based audit

**Real cross-document staleness found and fixed**, in the AI Dispute Resolution Engine's own
write-up (section 11): project-central described it as covering 5 connected products
("Collection, Payout, Connected Banking, BBPS, and YOBO"), but the actual
`ai-dispute-resolution-engine` repo's own README explicitly lists **6** connected products
throughout (Reseller included, confirmed via direct grep of that repo) — Reseller was added to
the AI engine's scope on 2026-07-23 per this repo's own `memory.md`, and every other individual
repo's README (Payout, Collection, confirmed directly this session) already correctly cites all 6.
Fixed 4 instances in project-central's README: the Overview paragraph, Business Purpose ("five" →
"six" bots), Stakeholders ("5" → "6" connected products), and Third-Party Integrations (added
Reseller to the product list). Also added the missing "Commission / Revenue Dispute" issue
category (added to the real repo on 2026-07-23, per `memory.md`, but never synced here).

**Verified still accurate, no fix needed:** the "Documentation depth is consistent across all 11
linked repos... `architecture-and-flow.md`, `docs/tech-and-skills.md`, `sample-rtm.md`" claim —
confirmed via direct file-existence check that `ai-dispute-resolution-engine` and `yobo` (the two
not otherwise touched this session) both have all three files. The "Shared Fintech Platform
Services" section already correctly lists all 6 products including Reseller — only the AI Dispute
Resolution Engine's own dedicated section 11 was stale.

## Pass 2: editorial/visual polish — scoped down, mostly not applicable here

- **No Mermaid diagrams exist in this file** (`grep -c '```mermaid'` = 0) — nothing to
  color-code.
- **No external links exist in this file** (`grep` found zero `http`) — repo paths are
  consistently shown as plain backtick-quoted text throughout (e.g. `github.com/ghanendra-sdet/
  fintech-collection-engine`), not as hyperlinks, in both the project table and every "📁 Repo:"
  line — this is a deliberate, consistent style choice (plain, copy-paste-friendly paths), not a
  broken/stale link, so left as-is rather than force-converting to `target="_blank"` links.
- **Cross-repo naming is this file's entire purpose** (it exists to name, link, and summarize the
  other 11 repos) — the "no self-referential cross-repo naming" Pass 2 rule from the other repos
  doesn't apply here; that rule targets AI-tell self-congratulatory asides in narrative docs, not
  an index whose job is literally to enumerate sibling repos.
- **Em-dash/AI-tell density checked and found low** (16 em-dashes across ~760 lines, mostly
  legitimate concise business-purpose connectors, not parenthetical AI-tell asides) — this file's
  bullet-list-heavy, condensed "enterprise portfolio entry" style reads differently from the
  narrative prose in the other 11 repos' docs, and didn't show the same formulaic-heading or
  contrast-crutch patterns found there. No rewording applied.

## Files changed this pass
`README.md` — modified, not committed. `learning.md` and `memory.md` deliberately untouched
(gitignored, local-only).

## Next steps if resuming
- Nothing is committed or pushed — user pushes manually when asked. No Co-Authored-By trailer.
- This completes the standing "sync project-central" obligation for the Reseller/AI-Dispute
  staleness that accumulated across this session's repo-by-repo work. All 11 linked repos now
  have both passes done; project-central itself has had its one applicable pass done.
