# Matthew Merioles: personal website

A static site built with HTML and one shared stylesheet. No build step or JavaScript is required.

## Preview

Run `python -m http.server 8000` in this directory, then open http://localhost:8000.

## Content

- `index.html`: home, section directory, and contact links
- `about.html`: engineering experience
- `projects.html`: list of project write-ups
- `blog/`: individual posts, currently draft outlines for t14x, drill, and midirep
- `music.html`: links to my music videos
- `recipes.html`: recipes and cooking notes
- `contact.html`: redirects old contact links to the homepage contact section
- `blog.html`: redirects old blog links to Projects

## Writing a post

Edit a draft in `blog/`, replacing the writing prompts with your own text. Remove its "Draft outline" label and the corresponding "(draft)" label in `projects.html` when ready. No publication dates have been assigned to the drafts.

For a new post, copy an existing post, change its title and content, and add a link in `projects.html`. Links to top-level pages, the stylesheet, and assets use `../` from the `blog/` folder. Keep navigation consistent across pages.

Shared typography, list spacing, mobile styles, and scrollbar spacing live in `style.css`.
