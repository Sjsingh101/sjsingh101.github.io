# sjsingh101.github.io — personal site package

Updated static site for Simranjeet Singh. Ready to push to the
`sjsingh101.github.io` repo after GitHub approval. Nothing here is
published yet.

## Files

- `index.html` — single page, inline CSS, no trackers, no external
  fonts or scripts. Dark/light via `prefers-color-scheme`.
- `404.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`

## What changed vs the live site (checked 2026-12-26)

- Education fixed: NSUT B.E. ECE 2018–2022 (live site said 2018–2022).
- Full timeline added: Adeptmind (present), Anakin YC S21 founding
  team, Sudoviz founding team, MIDAS Labs IIIT Delhi. Live site only
  mentioned Adeptmind.
- Projects: Trifecta, ClinicalNLP 2023.
- Profile links added: LinkedIn, GitHub. Live site had none
  visible.
- Positioning: broad AI developer (agents, LLM evaluation, security,
  backend). No availability or compensation line.
- Adeptmind metrics removed pending Simranjeet confirming they are
  safe to state publicly. Live site claims QA coverage 8% to 100%,
  40%+ infra cost cut, 10% latency cut. Do not re-add without his
  explicit confirmation. Same for ~300 QPS / under 350ms P95.

## SEO fixes (why Google does not pick it up)

- Descriptive `<title>` and meta description with name + role +
  location keywords.
- Canonical URL, `robots` meta, `robots.txt` with sitemap pointer,
  `sitemap.xml`.
- OpenGraph and Twitter card tags for link previews.
- JSON-LD `Person` schema with `sameAs` LinkedIn/GitHub, so
  Google can tie the site to the same person across profiles.
- Semantic HTML (`header`, `section`, `article`, headings in order),
  one fast page, no render-blocking assets.

Planned URLs, not live until publish: Trifecta live scanner
`https://sjsingh101.github.io/trifecta/` and repo
`https://github.com/sjsingh101/trifecta`. Publish Trifecta first, or
temporarily remove those two links.

Email omitted: no public email confirmed. Add only if Simranjeet
approves publishing one.

## Publish steps (Instinct, after GitHub approval)

1. Clone `sjsingh101/sjsingh101.github.io`, replace site files with
   this package, commit, push to `main`.
2. Repo Settings → Pages: source = deploy from branch `main`, root.
   Verify https://sjsingh101.github.io/ loads the new page and
   /robots.txt and /sitemap.xml resolve.
3. Google Search Console: add property
   `https://sjsingh101.github.io/` (URL-prefix), verify via HTML
   file or meta tag method, submit `sitemap.xml`, request indexing
   for the home page. Indexing takes days to weeks; the backlinks
   below speed it up.

## Add the site URL everywhere (needs Simranjeet approval per item)

- [ ] LinkedIn: Contact info → Website: https://sjsingh101.github.io/
- [ ] LinkedIn: Featured section, after Trifecta repo/article
- [ ] GitHub profile (github.com/sjsingh101): Website field
- [ ] GitHub profile README, if one exists or is created
- [ ] Resume PDF header, next revision

These backlinks are also what makes Google rank the site for his
name. Site alone is not enough.
