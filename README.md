<p align="center">
  <img src="assets/cover.png" alt="Cover: a laptop showing a portfolio grid next to a globe" width="100%" />
</p>

# Portfolio

Source code of my personal website, [nicolezattarin.github.io](https://nicolezattarin.github.io). It collects my work experience, education, skills and personal projects on a single page.

## Structure

The site is plain HTML, CSS and JavaScript, served by GitHub Pages with no build step.

| Path | Content |
| --- | --- |
| `index.html` | The whole page |
| `css/`, `fonts/` | Styles and icon fonts |
| `js/` | Bootstrap, jQuery and the page scripts |
| `images/` | Logos and project previews |

## Run locally

```bash
git clone https://github.com/nicolezattarin/nicolezattarin.github.io.git
cd nicolezattarin.github.io
python3 -m http.server 8000
```

Then open [localhost:8000](http://localhost:8000).
