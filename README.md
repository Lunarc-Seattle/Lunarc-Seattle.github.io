# lunarc-seattle.github.io

The source of my personal website, https://lunarc-seattle.github.io.

I'm Jie (Fia) Yin, a master's student in Information Systems at Northeastern University in San Jose and a TA for its graduate course on large language models. The site brings together my LLM post-training research, the software I've built, my work experience and my landscape design work.

It is one static page with no build step and no framework: plain HTML, CSS and JavaScript in index.html, with light and dark modes and a layout that works on phones. The first screen says who I am and what I build, with GitHub, Resume and Email buttons, a featured project and four key numbers. Once you scroll past it, a numbered navigation bar slides in at the top and marks the section on screen; its links scroll with a fast start and a firm stop.

The page opens with a short introduction: who I am, what I am working on now, and how to reach me. Research shows eight posters made from the project's real outputs: the question, the task, where models go wrong, the reward, training, results, what training changed, and a direct test of reading height above drainage. Projects, Experience and Design each show a list on the left and one entry at a time on the right; on phones the list becomes a row of chips that stays under the navigation bar. Each entry ends with a button to the next one, and each section with a button to the next section. The St. Augustine sea level rise entry brings the Python pipeline and its interactive page together: a muted loop of the old town flooding from today to +9 ft, a dot map where you move the sea level from 0 to 9 ft (drawn on a canvas from a dot grid I made from the pipeline's five inundation maps), what it found (roads that cut off dry homes, the pipeline's figures, Hurricane Matthew for scale), and the storm surge solver with its 70 second walkthrough and three stills. Every picture on the page is real work: recordings, figures, screenshots and design boards.

## What's in the repo

```
index.html                  the whole page: text, styles and scripts
robots.txt                  asks crawlers to stay off the site
images/
  portrait.jpg              profile photo, in About
  hero-poster.jpg           still of the featured project on the first screen
  og-preview.jpg            link preview image for LinkedIn and other sites, 1200 x 627
  simulator-reel.webp       looping recording of the storm surge simulator, in its project entry
  simulator-poster.jpg      still frame of the recording, shown when it is paused
  breath-training.jpg       Breath Training game screen and 3D model
  breath/                   Breath Runner: gameplay and web app tour recordings with their covers, three level loops (webp), four web app screens, design boards, sketches and the device model
  research/                 research posters, 01-project to 08-height-task, 1920 x 1080 at 2x
  rising-water/             old town loop (mp4 + poster), roads, Hurricane Matthew, solver stills
  ta/                       thumbnails of Northeastern SEIS's LinkedIn posts about my TA work, linked from the TA entry
  ambassador/               thumbnails of the LinkedIn and Northeastern in Silicon Valley Instagram posts from my ambassador years
  thumbs/                   small pictures beside each entry in the Projects, Experience and Design lists
  fig1_inundation_small_multiples.jpg    sea level rise pipeline figures
  fig2_land_loss_by_level.jpg
  fig3_sites_at_risk_3ft.jpg
  design/
    debary/                 DeBary Agrihood, 3 boards
    sri-lanka/              Mangrove Nourishment, 2 boards
    nanjing/                Intelligent Dynamic, 5 parts
pdf/
  fig1_inundation_small_multiples.pdf
  fig2_land_loss_by_level.pdf
  fig3_sites_at_risk_3ft.pdf
```

## Updating the site

Text lives in index.html. Each section has an id (about, research, projects, experience, design, contact), so searching for `id="projects"` jumps to the projects. Comments marked TODO point at the places that still need something from me.

- Photo: replace images/portrait.jpg with a square photo, at least 600 px wide.
- A picture in a gallery: every gallery is a `div class="gallery"`. Add a `figure class="g-slide"` with the image, a matching `button class="g-thumb"`, and the caption in the gallery's `data-gallery` list, in the same order. All pictures in one gallery share one frame, so they never change size while you click through.
- A design project: copy one tab button and its panel in the Design section, give both a new id, and put the boards in images/design/&lt;project&gt;/01.jpg, 02.jpg and so on. Boards are shown whole, never cropped.
- A project or a job: copy one tab and its panel in Projects or Experience the same way. A project without pictures is fine; its panel is text only.
- The audit tool, Bee Lab and Scardi don't have pictures yet. When they do, add a gallery to the entry.
- Research posters show only aggregate results and training-split sites (Kanapaha Prairie and other training cells), never validation or test site maps, cells or locations, so the held-out set stays out of model training data.

## Publishing

GitHub Pages serves the main branch from the repository root (Settings > Pages > Deploy from a branch). A push to main goes live within a minute or two. robots.txt asks every crawler, AI crawlers by name, not to collect the text, pictures or PDFs; LinkedIn's preview bot is still allowed so shared links show a preview. Only well-behaved crawlers follow it, and the files in this public repository can still be downloaded on GitHub. The GitHub website only uploads files up to 25 MB, so large PDFs are easier to push with git.

Other projects on this domain have their own repositories, such as the storm surge simulator at https://lunarc-seattle.github.io/st-augustine-slr/.

Text, images and design boards © Jie (Fia) Yin. Please ask before reusing them.
