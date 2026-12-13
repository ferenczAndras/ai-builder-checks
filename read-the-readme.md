# Read the README: what a list of "free tools" leaves out

Posts that list ten repos in ten slides are fun, and some of the tools are great. What the slide never shows is the
part you need before you build on one: the licence, what it pulls in, what it does by default, and whether its numbers
are still true. These checks take about ten minutes per tool.

## The licence file itself, not the badge

- **No licence file means no licence.** A README that says "open source, see the repository license" means nothing
  if the repository has no LICENSE file. Without one, the default is that you may look but not use. Skip it or ask the
  author.
- **A custom licence is not MIT.** Some libraries let you use their pieces in any product but forbid redistributing the
  library itself. That is fine for a product and wrong for a template you sell. Read the restriction.
- **"Free" can mean the free part.** Several component libraries are open, with a paid tier beside them. Know which
  pieces you are actually using.
- **The dependency has its own licence.** A permissively licensed component can need an animation or charting library
  under different terms. The README usually says so near the bottom.

## What it does by default

- Some tools send data out unless you switch it off. A web archiver may submit every URL you save to a public archive
  by default; that is great for public pages and wrong for a private one.
- One-line installers (`curl ... | bash`) run code you have not read. Use a reviewed copy instead
  ([before-you-run-a-repo.md](before-you-run-a-repo.md)).
- Telemetry, update checks and "phone home" features belong in your notes before the tool goes into a client project.

## Whether its numbers are still true

- Guides drift. A popular open YouTube SEO guide still gives a hashtag limit and a thumbnail file size that YouTube's own
  help pages had changed by December 2026. Check every number against the platform's own documentation, and write the
  day you checked it.
- Percentages in a tool's README ("40% more clicks") are someone's study, often a vendor's. Keep the method, drop the
  number unless you can see where it comes from.

## Is it the right tool at all

- Does it fit your stack, or does it bring a second one?
- Does it respect reduced motion, keyboard use and contrast, if it is a UI piece?
- Is it a tool for this job? A reconnaissance tool built for authorized security tests is not a lead source, however
  many emails it finds. Scraping a site whose terms forbid it is not a data strategy.

## The ten-minute vetting card

For every tool, one line each:

1. Licence: the file, its name, any restriction.
2. Pulls in: dependencies with their own terms.
3. Defaults: what it sends out, what it installs, what runs at start.
4. Maintained: last push, archived or not, issues answered.
5. Numbers: checked against the primary source on (date).
6. Fit: our stack, accessibility, the job.
7. Verdict: use, use for one narrow thing, or skip, with the reason.
