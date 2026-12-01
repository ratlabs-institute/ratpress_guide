# RatPress

The style guide and LaTeX class of RatPress, the journal of [RatLabs Institute](https://ratlabs-institute.github.io/en/ratpress/).

Every paper in RatPress is typeset with this class. It is built on KOMA-Script's `scrartcl` and follows the look of the institute's website: a Georgia-style serif in regular weight for text and headings, Inter for labels, and a warm monochrome palette. Every visual choice is a variable in one settings file, so changing a variable restyles the whole document.

[**See an example paper →**](example/example.pdf)

## Contents

| File | What it is |
| --- | --- |
| [`ratpress.cls`](ratpress.cls) | The document class |
| [`ratpress-settings.tex`](ratpress-settings.tex) | Every style variable, with its default |
| [`example/`](example/) | An example paper that uses every feature |

## Quick start

1. Put `ratpress.cls` and `ratpress-settings.tex` where LaTeX can find them: next to your paper, or on the search path through `TEXINPUTS` in a `latexmkrc`.
2. Start your paper with the class:

```latex
\documentclass{ratpress}          % digital: one-sided
\documentclass[print]{ratpress}   % print: two-sided with a binding offset, blank pages left empty
```

The class reads the `ratpress-settings.tex` next to the main document if there is one, and its own copy otherwise.

## Settings

`ratpress-settings.tex` lists every variable with its default.
Set one with `\rpset{name}{value}` and read it with `\rpget{name}`.

| Group | Variables |
| --- | --- |
| Language | `language` |
| Typefaces | `font` (gelasio, charter, pagella, libertine, cm), `labelfont` (inter, heros) |
| Sizes | `bodysize`, `linespacing`, `titlesize`, `captionsize`, `tablesize`, `footnotesize`, `headersize` |
| Page and paragraphs | `paper`, `textwidth`, `textheight`, `bindingoffset`, `parskip`, `sectionstart` (newpage, flow) |
| Colour | `textcolor`, `mutedcolor`, `rulecolor` |
| Floats | `floats` (anchored, natural), `floatgap`, `floatscope` (section, subsection, subsubsection) |
| Numbering | `theoremnumbering`, `equationnumbering` (section, document) |
| Header | `headerleft`, `headercenter`, `headerright` |
| Other | `linenumbers` (true, false), `bibstyle` |

## Front matter

```latex
\kicker{Preprint \textperiodcentered{} 2026}   % optional small uppercase line above the title
\title{...}
\author{...}
\affiliation{...}
\correspondence{...}
\latestversion{...}                         % optional link to the current version
\keywords{...}
\begin{document}
\maketitle
\begin{abstract} ... \end{abstract}
```

The keywords are printed under the abstract.

## Text

Paragraphs are separated by a space and not indented.
No paragraph leaves a single line at the top or bottom of a page, a heading never ends a page without at least two lines under it, and when a paragraph cannot otherwise be broken a slightly looser line is used rather than one running into the margin.

## Mathematics

`amsmath`, `mathtools`, and `bm` are loaded, with maths fonts matched to the text font.
Each kind of statement has its own numbering, so Definition 1.1 and Ansatz 1.1 can both exist.

| Style | Environments |
| --- | --- |
| Statement, italic body | `theorem`, `lemma`, `proposition`, `corollary`, `conjecture` |
| Definition, upright body | `definition`, `assumption`, `ansatz`, `hypothesis`, `example` |
| Remark, lighter label | `remark`, `note` |

Each takes an optional name, as in `\begin{theorem}[Convergence]`, and `proof` ends with a small filled square.

## Figures and tables

- Captions start with a short bold sentence saying what the figure shows, written with `\captiontitle{...}`, followed by the detail needed to read it.
- Figure captions sit below the figure, table captions above the table.
- Write each figure or table between two paragraphs, near where it is discussed; any placement option such as `[htbp]` is ignored.
- With the default `floats` setting, `anchored`, a figure or table never interrupts a paragraph.
  It is placed where it is written if it fits on the page, and otherwise the text carries on and it appears at the first paragraph break where it fits.
  If it is still waiting when the page is nearly full, it starts the next page, leaving at most `floatgap` of the page empty.
- A waiting figure or table is placed before the next heading at the `floatscope` level, so it never moves into the next section.
- `\FloatBarrier` places every waiting figure and table before continuing, and every page break from `\clearpage` does the same.
- `\rpfullpage{file}` in the preamble gives that figure a page of its own, with the image scaled to fill the space above its caption.
- The `floats` setting `natural` hands placement back to LaTeX, which uses space more tightly but may interrupt a paragraph.

## Example

[`example/example.tex`](example/example.tex) exercises every feature; [`example/example.pdf`](example/example.pdf) shows the result.
Build it from its folder with `latexmk -pdf example.tex`; its `latexmkrc` puts the class on the search path.
