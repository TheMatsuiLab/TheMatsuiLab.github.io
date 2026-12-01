# Matsui Lab website

Source code for the website of the **Matsui Laboratory** in the Department of Chemistry at Hunter College, The City University of New York.

**Live site:** https://thematsuilab.github.io

The lab, led by Professor Hiroshi Matsui, works on bionanotechnology and cancer research. Its projects include iron oxide nanocages for drug and gene delivery, exosome engineering, medical imaging and cancer diagnostics.

The site is plain HTML, CSS and a little JavaScript, served by GitHub Pages. There is no build step: when you commit a change to `main`, the live site updates within a minute or two.

## Built with Claude

This website was designed and built with [Claude](https://claude.ai), Anthropic's AI model, working with Sviatoslav Pisarev, a Ph.D. student in the lab. He directed the work and reviewed the content. Claude checked the publication list against PubMed and each paper's DOI record. Lab members keep the content up to date.

## Pages

- `index.html`: home page
- `research.html`: research programs, figures and references
- `team.html`: the principal investigator, lab members and alumni
- `members/*.html`: one page per member. `member-template.html` is the starting point for a new member.
- `publications.html`: the full publication list, with a search filter
- `contact.html`: email, phone, building and mailing address
- `404.html`: the page shown for broken links
- `sitemap.xml`, `robots.txt`: help search engines find the pages
- `google4afd1e2b5b88361f.html`: verifies the site with Google Search Console. Do not delete it.

## Editing

- **Text:** lives in the HTML files. The header and footer are repeated on every page, so if you edit them, change every page. The footer also shows an "Updated" month.
- **Styling:** `assets/css/style.css`. Colors and fonts are set at the top in `:root` (Hunter purple and gold), with a dark-mode block below it.
- **Behavior:** `assets/js/main.js` runs the mobile menu and the publication filter.
- **Images:** go in `assets/img/`, with member photos in `assets/img/team/`. `social-card.jpg` is the preview image shown when someone shares the site. Paper PDFs go in `assets/papers/`.

## Adding a member

1. Copy `members/member-template.html` to a new file, for example `members/jane-doe.html`, and fill it in. Each row of the profile is a `<div><dt>Label</dt><dd>Text</dd></div>` block. Delete the rows you do not need, and delete the "template page" notice at the top.
2. In `team.html`, copy one `<li class="person">…</li>` line into the right group, then change the link, initials, name and role. To start a new group, copy a whole `<div class="team-group">…</div>` block and change its heading.
3. Remove `<meta name="robots" content="noindex">` from the new page and add its address to `sitemap.xml`.
4. To add a photo, put a roughly square JPG in `assets/img/team/`. On the member page, replace the initials avatar with `<img class="avatar" src="../assets/img/team/jane-doe.jpg" width="150" height="150" alt="" aria-hidden="true">`. On the Team page, use the same tag with `width="64" height="64"` and drop the `../`.

## Adding a paper

1. In `publications.html`, copy one `<li class="pub">…</li>` block into the right year section. For a new year, copy a whole `<section class="pub-year">` and add the year to the "Jump to year" row.
2. Update the title, authors, journal, DOI, PubMed and PMC links.
3. Update the paper count. It appears in the heading, description and counter of `publications.html`, and twice on the home page (`index.html`). The home page also lists the four most recent papers.

## License

The code (the HTML structure, CSS and JavaScript) is released under the [MIT License](LICENSE). You are welcome to reuse it for your own lab's website.

The MIT License does **not** cover the site's content. The text, photographs of lab members and research figures belong to the Matsui Laboratory, the people pictured, or the journals that published the figures. Ask for permission before reusing them.
