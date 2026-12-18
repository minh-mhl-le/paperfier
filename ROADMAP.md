# Roadmap

Updated 2026-12-18. Paperfier turns an article URL or a Markdown file into a printable PDF with a fidelity report; the first version landed on 2026-10-01, and the README names one layout problem that is still open.

## Now
- **Fix how tall figures break across pages.** In the 20-page stress test described in the README, a tall network diagram spans two landscape pages and leaves one sparse page. Done when a tall figure fits one page or splits without leaving a sparse page, a fixture in `tests/` covers the case, and the README no longer lists it as open. (README.md, 9f68663)

## Later
- **Optional: capture more than the default page state.** A URL capture uses the page's loaded default state. It does not step through interactive tabs or crawl a documentation site, so content behind a tab never reaches the PDF. (README.md)

## Recently done
- Document the preview's limitations (9f68663)
- Create the article-to-paper toolkit with its CLI, agent skills, arXiv-style template and tests (3279dcf)
