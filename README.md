# lunarc-seattle.github.io

The source of my personal website, https://lunarc-seattle.github.io.

I'm Jie (Fia) Yin, a master's student in Information Systems at Northeastern University in San Jose and a TA for its graduate course on large language models. The site brings together my LLM post-training research, the software I've built, my work experience and my landscape design work.

It is one static page with no build step and no framework: plain HTML, CSS and JavaScript in index.html, with light and dark modes and a layout that works on phones. Two parts are interactive. In the sea level rise pipeline card you can move the sea level from 0 to 9 ft and watch St. Augustine flood; the map is drawn on a canvas from a dot grid I made from the pipeline's five inundation maps. In Design work, each project opens its full boards in a viewer.

## What's in the repo

```
index.html                  the whole page: text, styles and scripts
robots.txt                  asks crawlers to stay off the site
images/
  fig1_inundation_small_multiples.jpg    sea level rise pipeline figures
  fig2_land_loss_by_level.jpg
  fig3_sites_at_risk_3ft.jpg
  design/
    debary/                 DeBary Agrihood, 3 boards and a cover
    sri-lanka/              Mangrove Nourishment, 2 boards and a cover
    st-augustine/           flood and coastline urban design
    nanjing/                Intelligent Dynamic, 5 parts and a cover
pdf/
  fig1_inundation_small_multiples.pdf
  fig2_land_loss_by_level.pdf
  fig3_sites_at_risk_3ft.pdf
  resume.pdf
```

## Updating the site

Most updates are a file swap. Add a file with the name and folder below, and the page picks it up without any code change:

- Photo: images/portrait.jpg, square, head and shoulders or chest up, at least 600 px wide. Until it exists, the profile card shows my initials.
- Résumé: pdf/resume.pdf.
- Design boards: images/design/&lt;project&gt;/01.jpg, 02.jpg and so on, plus cover.jpg for the card.
- Bee Lab and Scardi garden boards: images/bee-lab.jpg and images/scardi.jpg replace the line drawings.
- Audit tool screenshot: images/audit-tool.jpg replaces the diagram.

Text lives in index.html. Each section has an id (about, news, research, work, experience, education, design, contact), so searching for `id="news"` jumps to the news list. Adding a board to a project, or a whole new project, also means editing that card's `data-gallery` list in the Design section.

## Publishing

GitHub Pages serves the main branch from the repository root (Settings > Pages > Deploy from a branch). A push to main goes live within a minute or two. robots.txt asks every crawler, AI crawlers by name, not to collect the text, pictures or PDFs; LinkedIn's preview bot is still allowed so shared links show a preview. Only well-behaved crawlers follow it, and the files in this public repository can still be downloaded on GitHub. The GitHub website only uploads files up to 25 MB, so large PDFs are easier to push with git.

Other projects on this domain have their own repositories, such as the storm surge simulator at https://lunarc-seattle.github.io/st-augustine-slr/.

Text, images and design boards © Jie (Fia) Yin. Please ask before reusing them.
