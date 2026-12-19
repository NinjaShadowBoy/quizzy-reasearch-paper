# Quiizy Campus Assistant: Research Paper

The LaTeX source for our March 2026 research paper: *An LLM-Based Bilingual Campus Assistant for Academic Service Access via RAG and Quiizy Integration: Design, Implementation, Cloud Deployment and Evaluation in a Central African University*.

We built and evaluated a bilingual (English/French) campus AI assistant that answers students' academic and administrative questions using RAG, integrates with Quiizy (our university's MCQ assessment platform), and deploys on AWS. The paper follows the Nunamaker research methodology and evaluates the system with a cognitive walkthrough and a TAM-based student survey.

- **Authors:** Moutcheu Somo Gift Anderson, Abena Alex Nelson Ryan, Foning Lackmata Luc-Xavier, Fotsing Kengne Weber, Chengho Fongang Marie Louise, Kouetche Simo Yann, and Takam Sokoudjo Ismael Ulrich.
- **Supervisor:** Dr.-Ing. Philippe Tamla.

## Read it

The compiled PDF is committed as [`main.pdf`](main.pdf), so you can read it straight on GitHub.

## Compile from source

You need TeX Live or MiKTeX (`pdflatex`, `biber`, `makeglossaries`) and Python with [Pygments](https://pygments.org) (for `minted`).

```bash
git clone https://github.com/NinjaShadowBoy/quizzy-reasearch-paper.git
cd quizzy-reasearch-paper
pip install Pygments

pdflatex -shell-escape main.tex
biber main
makeglossaries main
pdflatex -shell-escape main.tex
pdflatex -shell-escape main.tex
```

(`-shell-escape` is needed for `minted`; with `latexmk`, just run `latexmk -pdf -shell-escape main.tex`.)

## Layout

- `main.tex`: the paper
- `assets/include/elaboration.sty`: layout, title page, and packages
- `assets/include/bibliographie.bib`: bibliography
- `assets/include/glossar.tex`: glossary entries
- `images/`: UML/MVC/component diagrams and demo captures
