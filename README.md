# Second Order

A personal blog by Neal Ormsbee. Built with [Eleventy](https://www.11ty.dev/) and published to GitHub Pages.

## Add a post

1. Copy `posts/_example.md` to a new file in `posts/`, named with a short slug, for example `posts/hello.md`.
2. Fill in the front matter: `title`, `date` (YYYY-MM-DD), and optionally `description` and `tags`.
3. Write the post in Markdown below the front matter.
4. Commit and push to `main`. The site rebuilds and goes live automatically.

Files in `posts/` whose names start with `_` are templates only and are not published.

Because this repository is public, keep unfinished drafts out of the repo.

## Preview locally

```sh
npm install
npm start
```

Then open http://localhost:8080/second-order/

## Deploy

Pushes to `main` trigger a GitHub Actions workflow that builds the site and deploys it to GitHub Pages. The live URL is https://nealormsbee.github.io/second-order/
