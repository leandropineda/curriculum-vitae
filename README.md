# Curriculum Vitae

| Folder | Language | Source | PDF |
|---|---|---|---|
| `cv-largo-eng` | English (long) | `CV.tex` | `CV.pdf` |
| `cv-largo-esp` | Spanish (long) | `CV.tex` | `CV.pdf` |
| `cv-corto-esp` | Spanish (short, one page) | `cv_esp.tex` | `cv_esp.pdf` |

The English long CV is the source of truth. Keep the Spanish versions in sync with it.

## Building the PDFs with Docker

You only need Docker; no local LaTeX install. From the repository root:

```sh
docker run --rm -v "$PWD":/w -w /w texlive/texlive:latest-medium sh -c '
  tlmgr install hyphenat realscripts textpos isodate substr titlesec >/dev/null &&
  for d in cv-largo-eng:CV cv-largo-esp:CV cv-corto-esp:cv_esp; do
    (cd "${d%%:*}" &&
     xelatex -interaction=nonstopmode "${d##*:}.tex" >/dev/null;
     xelatex -interaction=nonstopmode "${d##*:}.tex" | grep -E "^Output written|^!")
  done
  rm -f */*.aux */*.log */*.out
  chown -R '"$(id -u):$(id -g)"' /w'
```

Each CV prints `Output written on <file>.pdf (N pages).` when it builds; lines starting with `!` are LaTeX errors. XeLaTeX runs twice so page references ("Page 1 of 3") resolve.

Notes:

- `texlive/texlive:latest-medium` is a few GB on first pull. The `tlmgr install` line adds the packages the medium scheme lacks.
- To build a single CV, `cd` into its folder and run the two `xelatex` commands for that file only.
- If a build stops with `File 'xyz.sty' not found`, add the missing package to the `tlmgr install` line.
