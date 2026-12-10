# Hugo-Harry

Harry's site based on [Hugo](https://gohugo.io/) and [Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack).

## Local build

Use Hugo and Dart Sass on your PATH. The versions are pinned in [the Pages workflow](.github/workflows/hugo.yaml). Run `hugo server -D` to include drafts in a local preview.

## Customization

Using MathJax instead of KaTeX in math mode, see `layouts/_partials/article/components/math.html`.

## Content conventions

Sections:

- content/page: Functional pages from the Stack theme.
- content/post: Regular posts
- content/blog: Casual posts