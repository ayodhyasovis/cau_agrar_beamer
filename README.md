# CAU Beamer Template — Agrar- und Ernährungswissenschaftliche Fakultät

A LaTeX Beamer presentation template for the **Faculty of Agricultural and Nutritional Sciences** at [Christian-Albrechts-Universität zu Kiel (CAU)](https://www.uni-kiel.de).

The template uses the official CAU faculty colour scheme (green, RGB 56 131 46) and banner graphics extracted from the official PowerPoint template.

> **Based on** the original CAU Beamer template by [Min Basnet](https://www.overleaf.com/latex/templates/cau-beamer-template), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).  
> This customization is also released under **CC BY 4.0**.

---

## Preview

| Title slide | Content slide |
|---|---|
| Green AEF banner + CAU logo + faculty label | Green AEF banner + CAU logo |

---

## Project structure

```
.
├── main.tex              # Main presentation file — edit this
├── CAU_AEF.sty           # Beamer theme (colours, layout, footer)
├── CAU_unilogo1.png      # Banner: title slide  (green + faculty label)
├── CAU_unilogo2.png      # Banner: TOC slide    (green + faculty label)
├── CAU_unilogo4.png      # Banner: content slides (green, no faculty label)
└── README.md
```

---

## Quick start

1. **Clone or download** this repository.
2. Open `main.tex` and fill in your metadata:
   ```latex
   \title{Your Title}
   \subtitle{Your Subtitle}
   \author{Your Name}
   \institute{Christian-Albrechts-Universität zu Kiel}
   \date{\today}
   ```
3. Compile with:
   ```bash
   pdflatex main.tex
   ```
   Or upload the whole folder to [Overleaf](https://www.overleaf.com) and set `main.tex` as the main file.

---

## Key options

### Toggle the Table of Contents slide

In `main.tex`, find the flag near the top of `\begin{document}`:

```latex
\newif\ifshowTOC
\showTOCtrue   % show TOC on slide 2
%\showTOCfalse % comment the line above and uncomment this to hide it
```

### Re-enable per-section TOC slides

In `CAU_AEF.sty`, uncomment the `\AtBeginSection` block at the bottom of the file.

### Adapt for another CAU faculty

Each CAU faculty has its own colour. Change the `ifg` definition in `CAU_AEF.sty`:

```latex
\xdefinecolor{ifg}{RGB}{56, 131, 46}   % AEF green  — change these values
```

Then replace `CAU_unilogo1.png`, `CAU_unilogo2.png`, and `CAU_unilogo4.png` with the banner images for your faculty (export from the official CAU PowerPoint template).

| Faculty | Colour (approx.) |
|---------|-----------------|
| Mathematisch-Naturwissenschaftliche | Orange `242 148 0` |
| Agrar- und Ernährungswissenschaftliche | Green `56 131 46` |
| Technische Fakultät | Blue `0 84 166` |
| Medizinische Fakultät | Red `190 30 45` |
| Wirtschafts- und Sozialwissenschaftliche | Teal `0 152 161` |
| Philosophische Fakultät | Purple `122 42 144` |
| Rechtswissenschaftliche | Dark red `160 27 48` |

*(Verify exact RGB values against the official [CAU Corporate Design](https://www.uni-kiel.de/de/universitaet/kommunikation-und-presse/corporate-design) before publishing.)*

---

## Overleaf

1. Create a new blank project on Overleaf.
2. Upload all files from this repository.
3. Set **main.tex** as the main document (Menu → Main document).
4. Hit **Recompile**.

---

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

You are free to share and adapt this template for any purpose, provided you give appropriate credit to the original author (Min Basnet) and this customization.

---

## Credits

- Original template: [Min Basnet](https://www.overleaf.com/latex/templates/cau-beamer-template)
- AEF faculty customization: based on the official CAU PowerPoint template for the Agrar- und Ernährungswissenschaftliche Fakultät
