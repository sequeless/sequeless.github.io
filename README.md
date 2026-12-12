# sequeless.github.io

This repository holds the Jekyll site for [sequeless.org](https://sequeless.org), the home of Sequeless on the web. GitHub Pages builds the site and serves it.

The pages share the layouts in [`_layouts/`](_layouts) and one stylesheet, [`assets/css/sequeless.css`](assets/css/sequeless.css). The Docs page lists the repositories in [`_data/modules.yml`](_data/modules.yml).

The Vocabulary page, at `/ns/meta/`, is the namespace document of `sq:`. It lists the terms in [`_data/vocabulary.yml`](_data/vocabulary.yml).

## Status

GitHub Pages serves the `main` branch at [sequeless.org](https://sequeless.org). The site has no versioned releases. Each push to `main` rebuilds the live site.

## Build and test

Prerequisites: Ruby 3 or later and Bundler. Run `bundle install` once to fetch the gems.

```sh
bundle exec jekyll build
bundle exec jekyll serve
```

`jekyll build` writes the site to `_site/` and fails on errors. `jekyll serve` starts a local preview. Open http://localhost:4000 in a browser while it runs.

## Custom domain

The [`CNAME`](CNAME) file sets the custom domain to `sequeless.org`. DNS uses root (`@`) records only:

| Host | Type | Value |
|------|------|-------|
| `@` | A | 185.199.108.153 |
| `@` | A | 185.199.109.153 |
| `@` | A | 185.199.110.153 |
| `@` | A | 185.199.111.153 |
| `@` | AAAA | 2606:50c0:8000::153 |
| `@` | AAAA | 2606:50c0:8001::153 |
| `@` | AAAA | 2606:50c0:8002::153 |
| `@` | AAAA | 2606:50c0:8003::153 |
