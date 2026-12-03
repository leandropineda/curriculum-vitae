# Curriculum Vitae

Built with [RenderCV](https://github.com/rendercv/rendercv) (MIT licensed): each CV is a YAML file in `src/`, rendered to PDF in `output/`.

| Source | PDF | |
|---|---|---|
| `src/en_long.yaml` | `output/Leandro_Pineda_CV_EN_long.pdf` | English, full |
| `src/en_short.yaml` | `output/Leandro_Pineda_CV_EN_short.pdf` | English, one page |
| `src/es_long.yaml` | `output/Leandro_Pineda_CV_ES_long.pdf` | Spanish, full |
| `src/es_short.yaml` | `output/Leandro_Pineda_CV_ES_short.pdf` | Spanish, one page |

`src/en_long.yaml` is the source of truth; keep the other three in sync with it. `src/design.yaml` holds the shared look (theme, margins) for all four.

## Building the PDFs with Docker

You only need Docker. From the repository root:

```sh
docker run --rm --network host -v "$PWD":/w -w /w/src python:3.12-slim sh -c '
  pip install -q --disable-pip-version-check --root-user-action=ignore "rendercv[full]==2.8" &&
  for cv in en_long en_short es_long es_short; do
    rendercv render "$cv.yaml" --quiet && echo "built $cv" || echo "FAILED $cv"
  done
  rm -rf rendercv_output
  chown -R '"$(id -u):$(id -g)"' /w'
```

Notes:

- Rendering needs internet access: RenderCV fetches its Typst template from `packages.typst.org`. `--network host` avoids TLS timeouts on hosts where Docker's bridge network has MTU issues (e.g. behind a WireGuard VPN); it is harmless elsewhere.
- To change the look of all CVs, edit `design.theme` in `src/design.yaml` (`classic`, `sb2nov`, `moderncv`, `harvard`, `engineeringresumes`, ...). See the [RenderCV docs](https://docs.rendercv.com/) for all fields.
- The short CVs must stay on one page; check the page count after editing them.
