# Stan Kikot: personal website

Live site: **https://stanbetyman-jpg.github.io**

A one-page website for CEOs: customer research, customer experience and AI strategy, based in Prague. Built with Claude in November 2026 and hosted free on GitHub Pages.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole website: text, design (CSS) and the career route drawing (JavaScript), all in one file |
| `sitemap.xml` | A map of the site's pages for Google |
| `robots.txt` | Tells search engines they may read everything, and where the sitemap is |
| `README.md` | This guide |

## How the page is built, top to bottom

1. **Hero:** headline "Out-innovate your competitors on evidence, not guesswork", then six CEO pain points. Each card has the pain, how Stan solves it, and a proof point.
2. **Numbers strip:** 15+ years, 3 continents, USD 1M, +10 NPS.
3. **What I do:** three services.
4. **Selected results:** six case studies.
5. **Testimonials:** three LinkedIn recommendations, shown with initials and role only.
6. **The route so far:** the rising career line, plus three career cards.
7. **How I work:** four steps (Frame, Listen, Test, Decide).
8. **Questions CEOs ask me:** six FAQ answers.
9. **Contact:** email, LinkedIn and a form that prepares a message to copy.

## How to make a change

1. Open the repository, click `index.html`, then the **pencil** icon (top right of the file).
2. Press **Cmd+F** to find the text you want to change. On a Mac it's Cmd, not Ctrl.
3. Edit the text.
4. Click **Commit changes...**, write a short note about what you changed, keep **"Commit directly to the main branch"**, and click **Commit changes**.
5. Wait about a minute, then reload the site with **Cmd+Shift+R** to skip the browser's saved copy.

**Before you commit, always check the start and the end of the file.** It must begin with `<!DOCTYPE html>` and end with `</html>`.

## Hidden parts that matter for Google and AI search

Inside `<head>` at the top of `index.html`:

- **Title and description:** what Google shows in search results.
- **Link preview tags** (`og:` and `twitter:`): the card shown when the link is shared on LinkedIn or WhatsApp.
- **Structured data** (the `application/ld+json` block): tells Google and AI assistants who Stan is, what he knows, where he's based, his LinkedIn, and the FAQ answers.

**If you change an FAQ answer on the page, change the same answer in the structured data too**, so they stay identical.

## When the site moves to its own domain (for example kikot.cz)

Replace `https://stanbetyman-jpg.github.io/` with the new address in:

- `index.html`: the canonical link, `og:url`, and every `url` and `@id` in the structured data
- `sitemap.xml`: the `<loc>` line
- `robots.txt`: the Sitemap line

Then in the repository go to **Settings, then Pages, then Custom domain**, enter the domain, and switch on **Enforce HTTPS**.

## Version history: nothing is ever lost

Every save is a **commit**. To see them all, click **Commits** (the clock icon) on the repository page.

- Click a commit to see what changed: red lines were removed, green lines were added.
- To bring back old text, copy it from the red lines and paste it into a new commit.

## Open to-dos

- [x] Register the site in Google Search Console and submit `sitemap.xml` (done 28 Nov 2026: verified with the google8c0999ff43d4fc77.html file, which must stay in the folder; sitemap submitted; indexing requested)
- [ ] Buy the domain (kikot.cz or stankikot.cz were free on 28 Nov 2026) and connect it
- [ ] Add a professional photo and a link preview image (1200 x 630 pixels)
- [ ] Ask 2 or 3 senior business contacts for fresh LinkedIn recommendations, then update the testimonials
- [ ] Add a hard result from the upcoming AI project to the "Our AI spend isn't paying off" card, and move that card to first place
- [ ] Optional: a Czech version, and a separate page for hiring managers ("Senior UX Researcher, Prague")
