# Connery Scotch

![Connery Scotch](documentation/poster/Connery-Scotch.jpg)

Connery Scotch is an authentic, modern reinterpretation of the classic Scotch Roman and early Bodoni models, designed to bridge traditional editorial warmth with contemporary versatility. It balances high legibility and a pleasant, even texture in small running text with strong, commanding presence at display sizes—featuring subtly varied serifs, asymmetrical terminals, and distinctive italic forms.

Central to the project is its structural versatility as a comprehensive editorial and display system. The family spans a 32-style variable font system, featuring 8 weights across two optical sizes (Text and Display), each with matching italics. It includes extensive Latin language coverage—supporting over 80 languages—along with small caps, multiple figure styles (proportional oldstyle, lining, tabular, fractions, superscripts, and subscripts), ligatures, and traditional fleurons.

Specimen designed by María Emilia Salomón: <a href="https://github.com/sergiorodtype/Connery-Scotch/blob/main/documentation/Connery-Scotch-specimen.pdf">Click here</a>.

| | |
|---|---|
| Design | Sergio Rodriguez ([Tintanegra Foundry](https://www.tintanegraletterpress.com)) |
| Style | Scotch Roman / Editorial & Display Serif |
| Styles | 32 static styles (8 weights × 2 optical sizes × Roman & Italic) + Variable Fonts |
| Axes | Weight (`wght`) 300–900, Optical Size (`opsz`) 10–96, Italic (`ital`) |
| Glyphs | 891 (Roman) / 879 (Italic) |
| Languages | Extended Latin (80+ languages) |
| Version | 1.000 |
| License | [SIL Open Font License 1.1](OFL.txt) |

## Axes

| Axis | Tag | Range | Default | Description |
|---|---|---|---|---|
| Weight | `wght` | 300–900 | 400 | Spans 8 named weights: Light (300), Book (350), Regular (400), Semibold (600), Bold (700), Extrabold (800), Heavy (850), and Black (900). |
| Optical Size | `opsz` | 10–100 | 10 | Interpolates smoothly from sturdy, legible running text (`10pt`) to high-contrast headlines (`96pt`). |
| Italic | `ital` | 0–1 | 0 | Upright Roman (`0`) and true calligraphic-inflected Italic (`1`) variable font files. |

## OpenType Features

| Tag | Feature |
|---|---|
| `smcp` / `c2sc` | Small capitals from lowercase and uppercase |
| `onum` / `lnum` | Oldstyle and lining figures |
| `pnum` / `tnum` | Proportional and tabular figures (both lining and oldstyle) |
| `frac` / `numr` / `dnom` | Prebuilt and arbitrary fractions, numerators, and denominators |
| `sups` / `subs` / `sinf` / `ordn` | Superscripts, subscripts, scientific inferiors, and ordinals |
| `liga` / `dlig` | Standard (`fi`, `fl`, `ff`, `ffi`, `ffl`, `fj`, `ffj`, `№`) and discretionary ligatures |
| `case` / `cpsp` | Case-sensitive punctuation/arrows and capital spacing |
| `locl` | Localized forms for extended Latin languages |
| `ss01` | Traditional fleurons and typographic ornaments |

## Web Usage

```css
@font-face {
  font-family: "Connery Scotch";
  src: url("ConneryScotch[opsz,wght].woff2") format("woff2");
  font-weight: 300 900;
  font-style: normal;
}

@font-face {
  font-family: "Connery Scotch";
  src: url("ConneryScotch-Italic[opsz,wght].woff2") format("woff2");
  font-weight: 300 900;
  font-style: italic;
}

.editorial-body {
  font-family: "Connery Scotch", Georgia, serif;
  font-weight: 400;
  font-optical-sizing: auto;
  font-variant-numeric: oldstyle-nums proportional-nums;
}

.display-headline {
  font-family: "Connery Scotch", Georgia, serif;
  font-weight: 700;
  font-variation-settings: "opsz" 100;
}
```

## Building

Connery Scotch was developed in Glyphs 4 (`.glyphspackage` sources in `sources/`). To build the fonts following the Google Fonts pipeline using `gftools builder`:

```bash
pip install gftools fontbakery
gftools builder sources/config.yaml
```

## License

This Font Software is licensed under the [SIL Open Font License, Version 1.1](OFL.txt).  
Copyright 2026 The Connery Scotch Project Authors (<https://github.com/sergiorodtype/Connery-Scotch>).
