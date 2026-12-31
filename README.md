# Signal

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Signal template for DevDojo.

A warm, canvas-styled SaaS marketing site: floating pill nav, a giant cursor-bar headline, a CSS-built product window, bento features, pricing, a changelog, and an Insights blog.

Five pages: Home, Features, Pricing, Changelog and Blog.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: js, favicon.svg, robots.txt
src/
  pages/             one file for each page
    blog/[posts.slug].html          one page for each entry of posts
  components/
    layouts/main.html              the page frame: head, nav, footer
    layouts/post.html              another page frame
    sections/                      the sections pages are made of
    footer.html, nav.html          parts every page shares
  data/
    site.json                      the site's name, navigation and settings
    collections/*.json             customers, faqs, features, integrations, plans, posts and the rest
  css/site.css       the theme: colours, type and motion
  css/theme.css      the colours and fonts the theme sets
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
