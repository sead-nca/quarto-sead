# Quarto SEAD

A light, single-column Quarto format for research articles and notes. Built on the Distill v2 grid, with Source Serif 4, Inter, MathML, numeric citations, reference previews and optional illustrated reading cards. The template includes a short Chinese note.

## Start a document

With Quarto installed, run this in an empty directory.

```sh
quarto use template sead-nca/quarto-sead
```

For an existing project, run `quarto add sead-nca/quarto-sead` from its root and set the format in a Markdown or Quarto document.

```yaml
---
title: A question about locality
lang: en
categories: [Note]
format: sead-html
---
```

Render with `quarto render`. The default output embeds fonts and local assets. The device supplies CJK fonts. For a site with shared assets, set `embed-resources: false` under `format.sead-html` and deploy the generated resource folders alongside the HTML.

## Articles

Use Quarto fields such as `author`, `date`, `citation`, `bibliography` and `other-links`. The SEAD wordmark points to the top of the document unless `sead-home` is set. Use `comments.giscus` only for an online edition with a configured discussion repository. This template does not enable comments by default.

### Reading cards

Supply a bibliography with a title and URL for the cited record. End the card with one citation on its own line. The title and destination come from that record.

```markdown
::: {.work-card data-section="results"}
**What changes when the grid grows?**

Follow the evolution of a single cell.

[@example]
:::
```

Omit `data-section` to link to the start of the work. To add an illustration, put an image such as `![Grid](grid.svg){.plate}` in its own paragraph after the heading. Ordinary citations outside cards use citeproc.

### Interactive figures

An article owns its scripts, data and models. Put a static figure inside a fenced div such as `::: {#example .interactive}`. Use `include-after-body` to attach an interactive counterpart with the classes and attributes `class="interactive" data-panel`. Apply `hidden` to the fallback only once the interactive view is ready. The print stylesheet restores the static figure. The extension ships without a model runtime.

## Provenance

See [notice.txt](_extensions/sead/notice.txt) for the Distill and Growing Neural Cellular Automata credits. The extension includes the upstream Apache 2.0 license and the OFL notices for both fonts. These notices describe their respective components.

Tested with Quarto 1.11.9. Run `quarto render template.qmd` to smoke-test this checkout.
