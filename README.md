# Project website: Context-Specific Causal Inference

A small [Jekyll](https://jekyllrb.com/) website for the Academy project, built
and hosted by GitHub Pages. You edit plain text files (Markdown and YAML) on
GitHub; the site rebuilds itself within a minute or two after each commit.
No HTML knowledge is needed for everyday updates.

## Publish on GitHub Pages (once)

1. Create a new repository on GitHub and upload the contents of this folder
   (or push it with git).
2. In the repository, go to **Settings → Pages**. Under *Build and
   deployment*, choose **Deploy from a branch**, select the `main` branch and
   the `/ (root)` folder, and save.
3. Open `_config.yml` and set the address:
   - project site at `https://USER.github.io/REPO`: set
     `url: "https://USER.github.io"` and `baseurl: "/REPO"`;
   - user/organisation site (`USER.github.io`) or a custom domain: leave
     `baseurl` empty.
4. After the first build, the site is at the address shown on the Pages
   settings screen. Check that each page and the logos load.

## Where to edit what

| To change… | Edit |
|---|---|
| Project title, PI name and e-mail, address, project period, logo paths | `_config.yml` |
| Front page text (headline, "in brief", recruitment band) | `index.md` |
| Background, key ideas, methods, impact | `about.md` |
| Work packages, research questions, milestones, timeline | `_data/workplan.yml` |
| Team members | `_data/team.yml` |
| Open positions: status, application link, deadline | `_data/positions.yml` |
| Postdoc and doctoral position texts | `group.md` |
| Project publications | `_data/publications.yml` |
| Key references and inline citations | `_data/references.yml` |
| Contact page | `contact.md` |
| Menu | `_data/navigation.yml` |
| The antibiotic example and its figure | `_includes/example.html`, `_includes/ldag-example.html` |
| Colours, fonts, layout | `assets/css/style.css` |

### Typical updates

**Add a publication.** Open `_data/publications.yml`, delete the line `[]`,
and add an entry by copying the commented template in that file. Newest
first.

**Open the application.** In `_data/positions.yml`, paste the advertisement
link into `apply_url` and add the `deadline`. An *Apply* button appears
automatically. When a position is filled, set `open: false` and add the new
person to `_data/team.yml` (a square photo can go in `assets/img/`).

**Cite a reference in the text.** Add it once to `_data/references.yml` with
a short `key`, then write `{% include cite.html key="yourkey" %}` in any page.
The citation links to the full entry on the Publications page.

## Logos (placeholders)

The files `assets/img/logo-jyu.svg` and `assets/img/logo-rcf.svg` are
placeholders. Replace them with the official logos, keeping the same file
names, or add new files and update the `logos:` paths in `_config.yml`:

- University of Jyväskylä logo: JYU's image bank (aineistopankki), linked from
  jyu.fi → *Media*.
- Research Council of Finland logo: the funder's logo and its usage
  instructions for funded projects are on aka.fi.

Follow both organisations' logo guidelines (clear space, minimum size, colour
versions). The logos appear at the bottom of the front page.

## Before going live: checklist

- [ ] Official project title (and acronym) in `_config.yml`
- [ ] Project period and funding decision details in `_config.yml`
- [ ] E-mail address and JYU profile link in `_config.yml`
- [ ] PI bio in `_data/team.yml` (replace the text in square brackets)
- [ ] Logos replaced
- [ ] Work-package timeline in `_data/workplan.yml` matches the final plan
- [ ] Position texts in `group.md` match the official advertisement

## Preview on your own computer (optional)

Requires Ruby. In this folder run:

```
bundle install
bundle exec jekyll serve
```

and open <http://localhost:4000>. Publishing does not need this step.

## Design notes

Colours and typefaces follow the University of Jyväskylä brand book (2024):
JYU blue `#002957` and beige `#EDE1CE` as main colours with white, orange
`#F1563F` as a sparing accent, and grey/blue tints for backgrounds. Headings
use Aleo Bold and body text Lato, both self-hosted in `assets/fonts/` under
the SIL Open Font License, so the site makes no requests to third-party font
services. The network illustration and the example figure are original
drawings; the JYU torch symbol is not used outside the official logo.
