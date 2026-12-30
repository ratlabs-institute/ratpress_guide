# RatPress

The LaTeX class used to typeset papers in [RatPress](https://ratlabs-institute.github.io/en/ratpress/), the press of RatLabs Institute.

## Files

| File | |
| --- | --- |
| `ratpress.cls` | The document class |
| `ratpress-settings.tex` | Every style variable, with its default |

The class compiles with pdfLaTeX and uses packages that come with a full TeX Live or MiKTeX install.

## Usage

Put both files next to your paper, or on the TeX search path, and start the paper with the class:

```latex
\documentclass{ratpress}          % digital: one-sided
\documentclass[print]{ratpress}   % print: two-sided, with a binding offset

\title{...}
\author{...}
\affiliation{...}
\keywords{...}

\begin{document}
\maketitle
\begin{abstract} ... \end{abstract}
...
\end{document}
```

Optional front matter: `\kicker{...}` for a small line above the title, `\correspondence{...}`, `\latestversion{...}` for a link to the current version, and `\licence{...}` for a licence line under the keywords.

## Settings

Every visual choice is a variable in `ratpress-settings.tex`.
Set one with `\rpset{name}{value}` and read it with `\rpget{name}`.
A `ratpress-settings.tex` next to the paper takes the place of the class's own copy.

| Group | Variables |
| --- | --- |
| Language | `language` |
| Typefaces | `font` (gelasio, charter, pagella, libertine, cm), `labelfont` (inter, heros) |
| Sizes | `bodysize`, `linespacing`, `titlesize`, `captionsize`, `tablesize`, `footnotesize`, `headersize` |
| Page | `paper`, `textwidth`, `textheight`, `bindingoffset`, `parskip`, `sectionstart` (newpage, flow) |
| Colour | `textcolor`, `mutedcolor`, `rulecolor` |
| Floats | `floats` (anchored, natural), `floatgap`, `floatscope` (section, subsection, subsubsection) |
| Numbering | `theoremnumbering`, `equationnumbering` (section, document) |
| Header | `headerleft`, `headercenter`, `headerright` |
| Other | `linenumbers` (true, false), `bibstyle` |

## Conventions

- **Captions** start with a short bold sentence, written with `\captiontitle{...}`, saying what the figure or table shows. Figure captions go below, table captions above.
- **Figures and tables** are written between two paragraphs, near where they are discussed. They never interrupt a paragraph or move into the next section; `\rpfullpage{file}` in the preamble gives a figure its own page.
- **Mathematics** has statement (`theorem`, `lemma`, `proposition`, `corollary`, `conjecture`), definition (`definition`, `assumption`, `ansatz`, `hypothesis`, `example`) and remark (`remark`, `note`) environments, each numbered separately.

## Licence

The class is copyright (c) 2026 Marat Akhmadejev and released under the GNU General Public License, version 3 or later (see `LICENSE`).
The licence covers the class itself, so the papers you write with it are your own and can carry any licence you like.
