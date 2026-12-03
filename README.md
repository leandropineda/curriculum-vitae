# Curriculum Vitae

Built with [RenderCV](https://github.com/rendercv/rendercv) (MIT licensed): each CV is a YAML file, rendered to PDF.

| Folder | Language | Source | PDF |
|---|---|---|---|
| `cv-largo-eng` | English (long) | `CV.yaml` | `CV.pdf` |
| `cv-largo-esp` | Spanish (long) | `CV.yaml` | `CV.pdf` |
| `cv-corto-esp` | Spanish (short, one page) | `cv_esp.yaml` | `cv_esp.pdf` |

The English long CV is the source of truth. Keep the Spanish versions in sync with it.

## Building the PDFs with Docker

You only need Docker. From the repository root:

```sh
docker run --rm --network host -v "$PWD":/w -w /w python:3.12-slim sh -c '
  pip install -q --disable-pip-version-check --root-user-action=ignore "rendercv[full]==2.8" &&
  for f in cv-largo-eng/CV.yaml cv-largo-esp/CV.yaml cv-corto-esp/cv_esp.yaml; do
    (cd "$(dirname "$f")" && rendercv render "$(basename "$f")" --quiet) &&
    echo "built ${f%.yaml}.pdf" || echo "FAILED $f"
  done
  rm -rf */rendercv_output
  chown -R '"$(id -u):$(id -g)"' /w'
```

Notes:

- Rendering needs internet access: RenderCV fetches its Typst template from `packages.typst.org`. `--network host` avoids TLS timeouts on hosts where Docker's bridge network has MTU issues (e.g. behind a WireGuard VPN); it is harmless elsewhere.
- Each YAML's `settings.render_command` writes the PDF next to it; intermediate files go to `rendercv_output/` (git-ignored, removed by the command above).
- To change the look, set `design.theme` in each YAML (`classic`, `engineeringresumes`, `sb2nov`, `moderncv`, `harvard`, …). See the [RenderCV docs](https://docs.rendercv.com/) for all fields.
