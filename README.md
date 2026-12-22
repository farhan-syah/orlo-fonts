# Orlo: a free sans-serif and coding font

Orlo is a free, open-source font family for apps, dashboards and code. It stays clear at small sizes and keeps numbers easy to compare.

- **Orlo Sans** is for tables, dashboards, forms and app interfaces.
- **Orlo Mono** is a monospace font for code editors, terminals and technical tables.
- **Orlo Arabic** matches Orlo Sans for Arabic, Persian, Urdu, Jawi and Kurdish. It is a [preview](#orlo-arabic-preview).

You can use them in personal and commercial work. They are based on [Geist](https://github.com/vercel/geist-font), [Inter](https://github.com/rsms/inter) and [Vazirmatn](https://github.com/rastikerdar/vazirmatn).

![Orlo Sans and Orlo Mono shown in several weights, with a table of measurements, a code sample and the full alphabet](specimen.png)

**[Download the latest release](https://github.com/farhan-syah/orlo-fonts/releases/latest)**

## What you get

- Nine weights, from Thin to Black, each with an italic in Orlo Sans and Orlo Mono
- Numbers that line up in columns. Orlo Mono does this by default, and Orlo Sans with [one setting](#optional-styles).
- Look-alike characters you can tell apart, such as `0` and `O`, or `l` and `I`. Orlo Mono does this by default, and Orlo Sans with [one setting](#optional-styles).
- Math signs, arrows, box-drawing lines and interface symbols
- Optional coding ligatures in Orlo Mono, such as `->` and `!=`
- Variable fonts, standard font files and web fonts

## Install

1. Download `OrloSans`, `OrloMono` or `OrloArabic` from the [latest release](https://github.com/farhan-syah/orlo-fonts/releases/latest) and unzip it.
2. Open the `ttf/static` folder. These files work in the most apps.
3. Install the fonts:
   - **Windows:** select all the files, right-click and choose **Install**.
   - **macOS:** select all the files, open them and choose **Install** in Font Book.
   - **Linux:** copy the files to `~/.local/share/fonts`, then run `fc-cache -f`.
4. Restart your app and choose **Orlo Sans**, **Orlo Mono** or **Orlo Arabic** from its font list.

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

1. Download `OrloKit` from the [latest release](https://github.com/farhan-syah/orlo-fonts/releases/latest), unzip it and copy the folder to your site.
2. Link its stylesheet:

```html
<link rel="stylesheet" href="/orlo-kit/orlo.css">
```

Write plain HTML. Headings, text, tables, forms and code get a clear size, weight and line height, and numbers line up in tables. Phones and tablets get larger text. Your own CSS always wins over the kit's.

| To get | Do this |
|---|---|
| Smaller, tighter text for a dense panel | Add `data-orlo-density="compact"` to the panel |
| Large text for a TV or wall display | Add `data-orlo-density="distance"` to `<html>` |
| Small print on any element | Add `class="orlo-caption"` |
| Serial numbers where `0` and `O` look different | Add `class="orlo-id"` |
| The right line height for Vietnamese or Arabic script | Set the language on the text, such as `lang="vi"` or `lang="ar"` |

Open `example.html` in the kit to see it at work.

### In a native app

`tokens.json` in the kit lists the same sizes, weights and line heights in the Design Tokens format. Pixel values are dp on Android and points on iOS and macOS. Set the `opsz` axis to the listed value, because only browsers set it for you.

## Languages

| | Orlo Sans | Orlo Mono |
|---|---|---|
| English, Spanish, French, German, Portuguese, Italian | Yes | Yes |
| Malay, Indonesian, Filipino, Turkish, Polish, Czech, Swedish | Yes | Yes |
| Russian, Ukrainian, Bulgarian, Serbian, Kazakh, Uzbek, Tajik, Turkmen | Yes | Yes |
| Greek | Yes | Yes |
| Vietnamese | Yes | Yes |
| Chinese, Japanese, Korean, Hindi, Thai | No | No |

For Arabic, Persian, Urdu, Jawi and Kurdish, use [Orlo Arabic](#orlo-arabic-preview).

Many other languages that use the Latin or Cyrillic alphabet also work. Orlo has no emoji.

For Chinese, Japanese or Korean text, list a font for that script after Orlo. The browser takes each character from the first font that has it:

```css
body { font-family: "Orlo Sans", "Noto Sans CJK SC", "Noto Sans CJK JP", sans-serif; }
```

## Orlo Arabic (preview)

Orlo Arabic is new, and nobody who reads the script has reviewed it yet. Check your own text before you use it in a finished product. If you read Arabic, Persian, Urdu, Jawi or Kurdish, [tell us what looks wrong](https://github.com/farhan-syah/orlo-fonts/issues).

It also has the Latin letters, numbers and signs of Orlo Sans, so one font covers mixed text. On a website, the Orlo kit uses it for Arabic letters without extra setup.

It has no italic, no Nastaliq style for Urdu, and few Quran recitation marks. Letters that only other languages use, such as Sindhi, are missing.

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

Orlo is built from Geist, Zeitgeist, Inter, Vazirmatn and Noto Sans Arabic. Thank you to the people who made them. [FONTLOG.txt](FONTLOG.txt) lists what came from each font.
