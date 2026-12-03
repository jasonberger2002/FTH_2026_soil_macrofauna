# [FTH_2026_soil_macrofauna](https://jasonberger2002.github.io/FTH_2026_soil_macrofauna/article/)
*(click above to access the rendered HTML website of the article)*

#### Students: Nelle KONCZAK; Juliette KIFFER; Nina FARAH; Jason BERGER

#### Project supervisors: Vincent FREYCON; Raphaël MARICHAL; Ariane MIRABEL

### Overview
<pre>
├── .github/                             # for website publishing
├── _site/                               # &lt;-- <b>[RENDERED OUTPUTS LOCAL]</b>
├── article/
│   ├── _extensions/                     # extensions for the stylisharticle-outline
│   ├── images/                          # for images not generated in the qmd
│   ├── colors.css                       # for adjusting html colors
│   ├── <b>index.qmd</b>                        # &lt;-- <b>[MAIN ARTICLE]</b> file used to render the article
│   └── stylisharticle.cls               # main controlling file for stylisharticle formatting
├── citation_style/                      # files for automated citation style
├── data/
│   └── <b>macrofauna_counts.xlsx</b>           # &lt;-- <b>[MAIN DATA FILE]</b>
├── qgis/
│   ├── layers/                          # QGIS layers used for the map/s
│   ├── maps/
│   └── scripts/
│       ├── <b>sampling_locations.R</b>         # &lt;-- <b>[HELPER SCRIPT]</b> for calculating sampling coordinates
│       └── ...
├── site_libs/                           # for website publishing
├── statistical_analysis/
│   └── <b>index.qmd</b>                        # &lt;-- <b>[MAIN STATISTICAL ANALYSIS]</b> detailed script
├── .gitignore
├── FTH_2026_soil_macrofauna.Rproj
├── _quarto.yaml                         # for rendering two sites in one repo
├── index.html                           # for setting article as repo landing page
├── macrofauna_refs.bib                  # reference list
├── package_citations.txt                # complete citations for all R packages used
└── README.md
</pre>

*Directory tree generated with [RepoTree](https://ascii-repotree.vercel.app/generator).*

### Software used:
- data analysis and presentation: [R](https://www.r-project.org/) v. 4.6.1 and [R Studio](https://docs.posit.co/ide/desktop-pro/2026.09.0/) v. 2026.09.0; report and statistical analysis document created using [Quarto](https://quarto.org/?utm_source=chatgpt.com) v. 1.10.18
- citation management: [zotero](https://www.zotero.org/) v. 10.0.8 with [Better BibTeX plug-in](https://retorque.re/zotero-better-bibtex/) v. 9.0.77 for automatic citation keys and updating bib file
- geographical data management and presentation: [QGIS](https://www.qgis.org/project/overview/) v. 3.40
- R packages: complete list of packages in file package_citations.txt

### Comments:
All input excel files contain a meta tab, please refer to those tabs for variable definitions. Variable names may vary slightly from the manuscript (French vs. English abbrevations)

#### Directory article:

index.qmd represents quarto document used to generate the article. This directory uses code from [memoiR](https://github.com/EricMarcon/memoiR), developed by Eric Marcon.
Copyright belongs to the original copyright holders.
The original software is licensed under the GNU General Public License v3.0 (GPL-3.0).
A copy of the license is available at: <https://github.com/EricMarcon/memoiR/blob/master/LICENSE.md> Modifications include adaptations to visual settings for this specific article.

#### citation_style:

apa.csl contains APA version 7 CSL style, obtained from the [Citation Style Language (CSL) project](citationstyles.org); it was adapted in apa_adapted.csl to resolve a journal title capitalization issue.

#### [Rendered statistical analysis supplement](https://jasonberger2002.github.io/FTH_2026_soil_macrofauna/statistical_analysis/)
*(click above to access the rendered HTML website of the supplementary statistical analysis)*



## Reproducing the article

**Requirements**

- [Quarto](https://quarto.org/docs/get-started/) and R
- LaTeX for the PDF: `quarto install tinytex`
- R packages: the article installs missing ones on first render

**Render (preferably from a terminal in the project root, not the RStudio Render button)**

```bash
# everything: article (PDF + HTML) and statistical analysis
quarto render

# or only the article
quarto render article/index.qmd

# or only the statistical supplement
quarto render statistical_analysis/index.qmd
```

Outputs are written to `_site/`. Open `_site/article/` and `_site/statistical_analysis/`.

**Note on RStudio:** the render button for the article's HTML version can fail in this project by trying to force stylisharticle on the supplement (due to the structure needed for publishing both qmd as websites). If it does, first render the statistical analysis and try again or , referably, use the commands above.
