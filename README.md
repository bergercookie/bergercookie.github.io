# bergercookie.dev

Source of [bergercookie.dev](https://bergercookie.dev): a Hugo site with the
PaperMod theme (a git submodule in `themes/PaperMod`). Pushing to `src`
builds and deploys the site to GitHub Pages
(`.github/workflows/hugo.yaml`).

## Local setup

The toolchain comes from [devbox](https://www.jetify.com/devbox): Hugo, rumdl
(Markdown lint), lychee (link checks), actionlint, pre-commit and Go (which
pre-commit uses to build actionlint).

```sh
devbox run setup   # fetch the theme submodule, install the git hooks
devbox shell       # or prefix each command with `devbox run`
```

## Writing

| Command | What it does |
| --- | --- |
| `devbox run new <slug>` | New draft at `content/post/<slug>.md` |
| `devbox run serve` | Live preview at <http://localhost:1313>, drafts included |
| `devbox run lint` | Lint the Markdown (`.rumdl.toml`) |
| `devbox run fmt` | Auto-fix lint issues |
| `devbox run links` | Build, then check internal links and anchors (offline) |
| `devbox run links-external` | Check external links in the content |
| `devbox run build` | Production build into `public/` |
| `devbox run check` | Run every pre-commit hook, as CI does |

New posts start with `draft: true`; set it to `false` to publish. Use fenced
code blocks (`` ```python {linenos=table} ``) rather than the `highlight`
shortcode, so the linter treats them as code.
