# Personal CV — Rajibul Alam Sourav

A personal CV website built from scratch with HTML5 and CSS3, submitted as part of an Internet Programming course assignment.

## Live Demo
🔗 [rajibulalam5.github.io/CV](https://rajibulalam5.github.io/css-report/)

## Built With
- HTML5
- CSS3
- Google Fonts (Inter)

## CSS Implementation

The stylesheet was written entirely from scratch with a focus on clean, professional presentation.

**Layout**
- The CV is centered on the page using `margin: 0 auto` with a fixed `width` of `210mm` (A4 size) so it looks consistent both on screen and when printed
- The header uses `display: flex` with `justify-content: space-between` to place the name/info on the left and the profile photo on the right
- Education entries also use flexbox for a two-column layout — institution on the left, dates on the right

**Typography**
- Inter (Google Fonts) is imported via `@import url()` for a clean, modern sans-serif look
- Font sizes are scaled carefully — headings at `28px`, section labels at `10.5px` with `letter-spacing: 2.5px` and `text-transform: uppercase` for a refined look
- Line heights are set to `1.65`–`1.7` throughout for comfortable readability

**Color & Visual Style**
- Primary text is `#111` (near black) for strong contrast
- Secondary text and dates use `#666` and `#777` to create visual hierarchy
- Accent color `#2563eb` (blue) is used for links and the job title
- Section dividers use `border-bottom: 1.5px solid #111` to clearly separate content areas

**Skills Table**
- Built with an HTML `` inside a bordered box (`border: 1px solid #e4e4e4`)
- Category column has a distinct `background: #f7f7f7` and `font-weight: 600` to stand out
- `border-collapse: collapse` is used to avoid double borders between cells

**Print Support**
- A `@media print` block removes the background and box shadow so the CV prints cleanly on A4 paper
- `@page { size: A4; margin: 0; }` ensures correct paper sizing when printing from the browser

## File Structure
```
├── index.html
├── style.css
├── profile.jpg
└── download.png
```

## Author
**Rajibul Alam Sourav**
[LinkedIn](https://www.linkedin.com/in/rajibulalam/) · [GitHub](https://github.com/rajibulalam5) · [Codeforces](https://codeforces.com/profile/rajibulalam)
