# Orlo: a free sans-serif and coding font

Orlo is a free, open-source font family for apps, dashboards and code. It stays clear at small sizes and keeps numbers easy to compare.

- **Orlo Sans** is for tables, dashboards, forms and app interfaces.
- **Orlo Mono** is a monospace font for code editors, terminals and technical tables.

You can use both in personal and commercial work. They are based on [Geist](https://github.com/vercel/geist-font) and [Inter](https://github.com/rsms/inter).

![Orlo Sans and Orlo Mono shown in several weights, with a table of measurements, a code sample and the full alphabet](specimen.png)

**[Download the latest release](https://github.com/farhan-syah/orlo-fonts/releases/latest)**

## What you get

- Nine weights, from Thin to Black, each with an italic
- Numbers that line up in columns. Orlo Mono does this by default, and Orlo Sans with [one setting](#optional-styles).
- Look-alike characters you can tell apart, such as `0` and `O`, or `l` and `I`. Orlo Mono does this by default, and Orlo Sans with [one setting](#optional-styles).
- Math signs, arrows, box-drawing lines and interface symbols
- Optional coding ligatures in Orlo Mono, such as `->` and `!=`
- Variable fonts, standard font files and web fonts

## Install

1. Download `OrloSans` or `OrloMono` from the [latest release](https://github.com/farhan-syah/orlo-fonts/releases/latest) and unzip it.
2. Open the `ttf/static` folder. These files work in the most apps.
3. Install the fonts:
   - **Windows:** select all the files, right-click and choose **Install**.
   - **macOS:** select all the files, open them and choose **Install** in Font Book.
   - **Linux:** copy the files to `~/.local/share/fonts`, then run `fc-cache -f`.
4. Restart your app and choose **Orlo Sans** or **Orlo Mono** from its font list.

### Which files do I need?

| Folder | Use it for |
|---|---|
| `ttf/static` | Most desktop apps. One file per style. |
| `ttf/variable` | Design apps that support variable fonts. One file holds every weight. |
| `webfonts` | Websites |

Install `ttf/static` or `ttf/variable`, not both. Two copies of one font can clash in the font list.

## Use Orlo Mono in VS Code

Install Orlo Mono, then add this to your `settings.json`:

```json
"editor.fontFamily": "'Orlo Mono', monospace",
"editor.fontLigatures": "'calt', 'ss01'"
```

The second line turns on coding ligatures. Leave it out to see every character as typed.

## Use Orlo on a website

1. Copy the files you need from the `webfonts` folder to a `fonts` folder on your site.
2. Add this CSS:

```css
@font-face {
  font-family: "Orlo Sans";
  src: url("/fonts/OrloSans%5Bopsz,wght%5D.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}
@font-face {
  font-family: "Orlo Sans";
  src: url("/fonts/OrloSans-Italic%5Bopsz,wght%5D.woff2") format("woff2");
  font-weight: 100 900;
  font-style: italic;
  font-display: swap;
}
@font-face {
  font-family: "Orlo Mono";
  src: url("/fonts/OrloMono%5Bwght%5D.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}
@font-face {
  font-family: "Orlo Mono";
  src: url("/fonts/OrloMono-Italic%5Bwght%5D.woff2") format("woff2");
  font-weight: 100 900;
  font-style: italic;
  font-display: swap;
}

body { font-family: "Orlo Sans", sans-serif; }
code { font-family: "Orlo Mono", monospace; }

/* Line up numbers in tables */
td { font-variant-numeric: tabular-nums; }
```

Each file holds every weight from 100 to 900. Browsers also open up Orlo Sans for you at sizes below 14 px.

## Languages

| | Orlo Sans | Orlo Mono |
|---|---|---|
| English, Spanish, French, German, Portuguese, Italian | Yes | Yes |
| Malay, Indonesian, Filipino, Turkish, Polish, Czech, Swedish | Yes | Yes |
| Russian, Ukrainian, Bulgarian, Serbian, Kazakh, Uzbek, Tajik, Turkmen | Yes | Yes |
| Greek | Yes | No, only the letters common in math and engineering, with their capitals |
| Vietnamese | Yes | Yes |
| Chinese, Japanese, Korean, Arabic, Hindi, Thai | No | No |

Many other languages that use the Latin or Cyrillic alphabet also work. Orlo has no emoji.

For Chinese, Japanese or Korean text, list a font for that script after Orlo. The browser takes each character from the first font that has it:

```css
body { font-family: "Orlo Sans", "Noto Sans CJK SC", "Noto Sans CJK JP", sans-serif; }
```

## Optional styles

Turn these on in your design app's OpenType panel, or in CSS with `font-feature-settings: "ss01";`.

**Orlo Sans**

| Code | What it does |
|---|---|
| `tnum` | Gives every digit the same width, so columns line up |
| `ss01` | Makes `0`, `I` and `l` easy to tell apart |
| `zero` | Adds a slash to the zero |
| `case` | Lifts brackets and dashes to match capital letters |
| `frac` | Turns `1/2` into a proper fraction |
| `sups`, `subs` | Small raised or lowered characters, such as m² and H₂O |

**Orlo Mono**

| Code | What it does |
|---|---|
| `ss01` | Joins code symbols such as `->`, `=>`, `!=` and `===` |
| `calt` | Gives wide letters such as `m` more room beside narrow ones. Columns stay aligned. It is on by default. |

## Licence

Orlo is free under the [SIL Open Font License 1.1](OFL.txt).

- **You can** use it in commercial work, put it in apps and websites, change it and share it.
- **You cannot** sell the font files on their own.
- **If you share the fonts or a changed version,** keep the same licence and include `OFL.txt`.

## Help and credits

Found a character that looks wrong or is missing? [Open an issue](https://github.com/farhan-syah/orlo-fonts/issues) with the character, the app, the text size and a screenshot.

Orlo is built from Geist, Zeitgeist and Inter. Thank you to the people who made them. [FONTLOG.txt](FONTLOG.txt) lists what came from each font.
