`SHOW_HEADER`: true to show, false to hide (default: true)
`SHOW_FOOTER`: true to show, false to hide (default: true)

`FOOTER-UPPER-SEP`: footer upper separator (default: " | ")
`FOOTER-LOWER-SEP`: footer lower separator (default: " | ")

`FOOTER-SHOW-SUBTITLE`: show subtitle in footer? (default: true)

`ADMONITION-NUMBERING`: enable numbering for admonitions? (default: false)

`FONT`: font to use (Note: the default font is "Unistra A", a font that can only be downloaded by students and staff from the University of Strasbourg. If the font is not installed on your computer, Segoe UI or Roboto will be used as a fallback, in that specific order.)

`LANGUAGE`: value to use for `#text()` function `lang` parameter (see https://typst.app/docs/reference/text/text/#parameters-lang). (default: "fr")

`QUOTES`: type of left/right quote to use for the custom "Quote" element
```typst
#let QUOTES = (
  left: "«",
  right: "»",
)
```

`DEBUG`: use debug mode? (default: false)