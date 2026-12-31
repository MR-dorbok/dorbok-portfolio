<div align="center">

# dorbok.xyz — Personal Portfolio

**Bilingual (Arabic / English) personal site for Mohamed Dorbok, Backend Developer (Laravel & PHP).**
Static, dependency-free and built for speed: no framework, no build step, no JavaScript required to read it.

[![Live](https://img.shields.io/badge/Live-dorbok.xyz-f59e0b?style=flat-square&logo=googlechrome&logoColor=white)](https://dorbok.xyz)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![RTL](https://img.shields.io/badge/RTL-Arabic--first-16a34a?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

---

## Screenshots

| Arabic (RTL) — desktop | English — desktop |
|---|---|
| ![Arabic](screenshots/01-arabic-desktop.png) | ![English](screenshots/02-english-desktop.png) |

| Arabic — mobile |
|---|
| <img src="screenshots/03-arabic-mobile.png" width="320" alt="Arabic mobile" /> |

---

## Overview

This is the source of [dorbok.xyz](https://dorbok.xyz), my personal portfolio and CV. It is a hand-written static site: two HTML documents (Arabic at `/`, English at `/en/`) sharing one stylesheet, one icon set and two self-hosted font families.

**Why static?** A CV site has one job — load instantly, look right on a phone, and be readable by search engines. A framework would add build steps and bytes without adding value, so the whole site is plain HTML and CSS.

## Features

- **Two full languages** — Arabic (`dir="rtl"`) and English (`dir="ltr"`), each a complete page rather than a translation layer.
- **Self-hosted fonts** — Inter (Latin) and IBM Plex Sans Arabic, `woff2`, preloaded, no third-party font requests.
- **Complete SEO metadata** — canonical URLs, `hreflang` alternates (`ar`, `en`, `x-default`), Open Graph and Twitter cards, `robots.txt` and `sitemap.xml`.
- **Structured data** — `schema.org` JSON-LD `Person` and `ProfilePage` markup, so search engines read the CV correctly.
- **Print-friendly** — the same page prints cleanly as a paper CV.
- **No tracking, no cookies, no JavaScript dependencies.**

## Project structure

```
.
├── index.html          # Arabic version (RTL, default)
├── en/
│   └── index.html      # English version (LTR)
├── pf/
│   ├── styles.css      # single stylesheet for both languages
│   ├── fonts.css       # @font-face declarations
│   ├── fonts/          # self-hosted woff2 files
│   ├── portrait.jpg    # profile photo
│   ├── og.jpg          # social share image (1200×630)
│   └── favicon.svg
├── robots.txt
└── sitemap.xml
```

## Local preview

No tooling needed — open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# Arabic:  http://localhost:8000/
# English: http://localhost:8000/en/
```

## Deployment

Upload the folder to any static host (or the web root of a VPS/Nginx). There is nothing to build and no environment variables.

```
# Nginx example
root /var/www/dorbok.xyz;
index index.html;
```

## Sections

Professional summary · work experience (Alamir Group, Roya TV, DMF, freelance) · selected projects · technical skills · education · languages · contact.

## License

Code released under the [MIT License](LICENSE). The personal content — name, CV details, portrait and contact links — stays the property of Mohamed Dorbok and may not be reused to represent someone else.
