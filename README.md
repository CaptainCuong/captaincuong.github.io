# Cuong Dang's Website

Personal academic website of Cuong Dang, Ph.D. student in Electrical and Computer
Engineering at Virginia Tech. Built with [Jekyll](https://jekyllrb.com/) and hosted on
GitHub Pages at <https://captaincuong.github.io>.

## Quick start

### 1. Install Jekyll (once)

Using conda, so no `sudo` is needed:

```bash
conda create -n jekyll -c conda-forge ruby compilers make -y
conda activate jekyll
gem install jekyll webrick
```

### 2. Run the site locally

```bash
conda activate jekyll
cd captaincuong.github.io
jekyll serve --livereload
```

Open <http://localhost:4000>. The site rebuilds and the browser refreshes whenever you
save a file. Restart the server after editing `_config.yml`.

| Task | Command |
|---|---|
| Serve with live reload | `jekyll serve --livereload` |
| Build once into `_site/` | `jekyll build` |
| Rebuild on every save, no server | `jekyll build --watch` |
| Clear the build and cache | `jekyll clean` |
| Stop the server | `Ctrl+C` in its terminal |
| Stop a server running elsewhere | `pkill -f "jekyll serve"` |

> Use **Ctrl+C**, not Ctrl+Z, to stop the server. Ctrl+Z only pauses it, and the paused
> server keeps port 4000 busy.

### 3. Viewing a site served on a remote machine

If Jekyll runs on a remote server, forward its ports to your own computer over SSH:

```bash
ssh -L 4000:localhost:4000 -L 35729:localhost:35729 <user>@<server>
```

Then open <http://localhost:4000> on your computer and keep the SSH session open.
Port 4000 is the site and port 35729 is live reload. A plain `ssh -L` tunnel is usually
much faster than VS Code's Ports tab.

### 4. Publish

GitHub Pages builds and deploys the site automatically on every push to `master`:

```bash
git add -A
git commit -m "Describe the change"
git push origin master
```

The live site updates within a minute or two.

## How to update content

Most content lives in YAML files under `_data/`, so you rarely need to touch HTML.

| What | Where |
|---|---|
| Name, title, photo, email, social links | `_data/main_info.yaml` |
| Publications | `_data/publications.yaml` |
| Vitae timeline | `_data/experience.yaml` |
| About, News, Education, Teaching, Talks, Awards | `index.html` |
| Blog posts | `_blogs/` |
| Navigation menu | `_layouts/default.html` |
| Colours and styles | `libs/custom/my_css.css` |

### Add a publication

Add an entry at the top of `_data/publications.yaml` and put its image in
`assets/publications/<folder>/`:

```yaml
  - title: "Paper Title"
    image: "/assets/publications/2026_my_paper/figure.png"
    authors: "First Author, <span class=\"cuong_author\">Cuong Dang</span>, et al."
    venue: "Arxiv"                 # or e.g. "KDD 2026"
    paper_pdf: "https://arxiv.org/abs/XXXX.XXXXX"
    paper_id: "my_paper"           # unique; used by News links
    types: ["llm", "safety"]       # topic tabs: post-train, interpretability, safety, llm, gnn
    selected: y
```

Optional fields:

- `authors_full`: the complete author list. When it is set, "et al." in `authors` becomes
  a link that expands to the full list.
- `image_width`: display width of the image, for example `"70%"`. Defaults to `100%`.
- `slides`, `poster`, `video`, `code`: extra buttons under the paper.

Which tab a paper appears in:

- **Selected**: accepted papers with `selected: y`, i.e. `venue` is neither `"Arxiv"`
  nor `"Released Soon"`.
- **Preprint**: papers with `venue: "Arxiv"` or `venue: "Released Soon"`. When a paper
  is accepted, change its `venue` and it moves to Selected automatically.
- **Topic tabs**: every paper whose `types` includes that topic.

### Add a News item

Add an `<li>` at the top of the News list in `index.html`:

```html
<li>
  <b class="news-date">[Oct 2026]</b> &nbsp&nbsp
  <i class="fa-solid fa-book-open"></i> Our preprint "<span class="paper_tit" onclick="scrollToPaper('my_paper')">Paper Title</span>" has been released.
</li>
```

`scrollToPaper('<paper_id>')` opens the tab that holds the paper and scrolls to it.
Icons in use: `fa-book-open` (preprint), `fa-award` (acceptance), `fa-microphone` (talk),
`fa-champagne-glasses` (celebration).

### Add a Vitae entry

Add an item to `_data/experience.yaml`:

```yaml
- place: "Organization"
  time: "Sep 2025 - Present"
  title: "Role"
  subtitle: "One-line description"
  category: "work"                 # or "school"
  link: "https://example.com/"
```

### Write a blog post

Create `_blogs/<post-name>.html` with front matter like this, and put its images and
videos in `assets/blogs/<post-name>/`:

```yaml
---
layout: blog
title: "Post Title"
subtitle: "One-line subtitle"
date: 2026-11-16
summary: "Short description shown on the Blogs page."
thumbnail: /assets/blogs/<post-name>/thumbnail.jpg
tags: [Computer Vision, Object Tracking]
featured: true
links:
  - name: Code
    url: https://github.com/...
---
```

The post is served at `/blogs/<post-name>/` and listed automatically on the Blogs page.
Posts support LaTeX math through KaTeX (`\( ... \)` inline, `\[ ... \]` display) and
Video.js players (`<video class="video-js" ...>`).

## Project structure

```
_config.yml           Jekyll configuration and collections
_data/                Site content (profile, publications, experience)
_layouts/             Page templates (default, blog)
_includes/            Reusable snippets (blog card, author list, visitor maps)
_blogs/               Blog posts
blogs/index.html      Blogs listing page
index.html            Homepage
libs/custom/          Site CSS and JavaScript
libs/external/        Third-party CSS and JavaScript
assets/               Images, PDFs, CV, videos
talk-slides/          Talk slides (PDF)
```

## Credits

Based on [Martin Saveski's](http://web.media.mit.edu/~msaveski/) website template.

- Framework: [Jekyll](https://jekyllrb.com/)
- CSS: [Skeleton](http://getskeleton.com/), [Skeleton Tabs](https://github.com/nathancahill/skeleton-tabs),
  [Timeline](https://codepen.io/NilsWe/pen/FemfK)
- Icons: [Font Awesome](https://fontawesome.com/), [Academicons](https://jpswalsh.github.io/academicons/)
- JS: [jQuery](https://jquery.com/)
- Blog extras: [KaTeX](https://katex.org/), [Video.js](https://videojs.com/)
