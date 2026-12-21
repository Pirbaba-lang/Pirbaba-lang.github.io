site.css — static utility CSS generated once from the Tailwind CSS
Play v3.4.17 build (rendering index.html + 404.html and saving the
generated sheet), so the page ships no 407 KB CSS runtime. Tailwind
CSS is MIT licensed:
https://github.com/tailwindlabs/tailwindcss/blob/main/LICENSE
Regeneration procedure: see the header comment in site.css.

Fonts vendored under assets/fonts (OFL), subset to 4 WOFF2 files:
Hind Siliguri Regular + Bold (Bangla U+0980-09FF + Latin body),
Space Grotesk Bold (display), JetBrains Mono Regular (code).
Subset ranges: Latin, general punctuation, arrows; Bengali block for
Hind Siliguri, with all layout features kept for correct shaping.
Metric-matched local fallbacks are declared in scripts/build_site.prr.
License texts OFL-*.txt beside them.
