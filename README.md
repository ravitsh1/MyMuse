# Muse

Muse is the MyMuse font family for Hebrew and English, for web and desktop.

Weights: Thin (100), Regular (400), Bold (700), Black (900), plus a variable font (100 to 900).

## Files

- `fonts/desktop/` - TTF files for installing on a computer (Word, Figma, Photoshop)
- `fonts/web/` - WOFF2 files for websites
- `muse.css` - ready `@font-face` rules for the web files
- `OFL.txt` - the license, keep it next to the font files

## Install on Windows

Select the four TTF files in `fonts/desktop/`, right click, Install. The fonts appear as Muse, Muse Thin and Muse Black.

## Use on a website

Copy `fonts/web/` and `muse.css` to the site, then:

```css
body { font-family: "Muse", Arial, sans-serif; line-height: 1.55; }
```

In Elementor: Custom Fonts, add a font named Muse and upload the WOFF2 files with weights 100, 400, 700, 900.

## License and credit

Muse is based on Noto Sans Hebrew, Copyright 2022 The Noto Project Authors (https://github.com/notofonts/hebrew).

Changes from the original: renamed, scaled to 93%, reshaped Hebrew letters vav, het, final mem, final nun, samekh, ayin and final pe, a wider M, and Latin letters resized so that capitals and tall lowercase letters match the height of lamed.

Licensed under the SIL Open Font License 1.1, see `OFL.txt`. Free to use, modify and share under the same license.

## עברית

Muse הוא הפונט של MyMuse לעברית ולאנגלית, לאתרים ולמחשב. משקלים: דק, רגיל, בולד ובלאק, וגם קובץ משתנה.

להתקנה במחשב: לסמן את ארבעת קובצי ה-TTF בתיקייה `fonts/desktop`, קליק ימני, התקנה. לאתר: קובצי ה-WOFF2 בתיקייה `fonts/web` יחד עם `muse.css`.

הפונט מבוסס על Noto Sans Hebrew ומופץ ברישיון SIL Open Font License 1.1, מותר להשתמש, לשנות ולשתף באותו רישיון.
