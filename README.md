# Skilled | Responsive E-Learning Landing Page

A responsive landing page for a fictional e-learning platform, built as a front-end practice project using **HTML5, CSS3 and Sass (SCSS)**.

The goal of this project is to strengthen core web development skills through semantic markup, responsive layouts, reusable styling and a consistent visual design. It is a **static website concept**, not a functioning course platform.

## Technologies

- **HTML5** for the page structure and content.
- **CSS3** for layouts, typography, colours and visual effects.
- **Sass (SCSS)** for the stylesheet authoring workflow, compiled into browser-ready CSS.

No JavaScript framework, back-end or database is required for this design.

## Page sections

- **Header:** Skilled branding and a primary call-to-action.
- **Hero:** headline, supporting description, illustration and floating statistics for members and course hours.
- **Courses:** a highlighted introductory card and five course cards covering Animation, Design, Photography, Crypto and Business.
- **Footer:** alternate logo and a repeated call-to-action.

The “Get Started” links currently use `href="#"` as placeholders; they do not implement enrolment or navigation to course pages.

## Responsive design

The page uses a mobile-first approach with CSS media queries to adapt the layout across screen sizes:

| Breakpoint | Layout behaviour |
| --- | --- |
| Below 768px | Stacked content and a mobile hero illustration. |
| 768px and above | Two-column course grid, split hero layout and a tablet background image. |
| 1024px and above | Refined hero widths, spacing and image positioning. |
| 1200px and above | Three-column course grid and further desktop spacing adjustments. |

A centred `.container` limits content width, while CSS Flexbox handles header, footer and hero alignment. CSS Grid arranges the course cards.

## Technical highlights

### HTML5

- Semantic elements such as `main`, `header`, `nav`, `article` and `footer`.
- Headings, paragraphs and links organised into a clear content hierarchy.
- Descriptive `alt` attributes for logos, icons and images.
- Viewport metadata for responsive rendering.
- Open Graph metadata, favicon references and a web manifest reference.

### CSS3

- **Flexbox** for horizontal alignment and flexible sections.
- **CSS Grid** for the responsive course-card layout.
- **Media queries** at `768px`, `1024px` and `1200px`.
- **Gradients** on prominent call-to-action buttons and section backgrounds.
- **Hover states** for links and buttons.
- **Absolute positioning** for floating statistics and course icons.
- **Box shadows**, rounded corners and controlled spacing.
- **Responsive images** and breakpoint-specific hero imagery.
- **Plus Jakarta Sans** loaded through Google Fonts.
- **Normalize.css** and **HTML5 Boilerplate** base styles for more consistent browser defaults and helper classes.

### Sass (SCSS)

Sass was used as a CSS preprocessor during development. The supplied stylesheet is compiled CSS, including nested-selector output and a source-map reference. Sass source files are not included in the supplied files, so the exact source structure, partials, variables or mixins cannot be verified.

The browser loads the compiled stylesheet via:

```html
<link rel="stylesheet" href="css/style.css">
```

If the repository includes the original SCSS sources, they can be compiled with the Sass CLI, for example:

```bash
npx sass scss/style.scss css/style.css
```

Adjust the source path to match the actual repository structure. The compiled CSS is what browsers use when the site is published.

## Running locally

1. Clone or download the repository.
2. Keep the HTML file, compiled CSS and image assets in their expected relative locations.
3. Open `index.html` in a browser.

A typical published structure is:

```text
project/
├── index.html
├── css/
│   └── style.css
├── img/
│   └── ...
└── README.md
```

The image directory must include the assets referenced by the HTML and CSS. This structure is illustrative; the provided files were named `index 2.html` and `style 3.css`, so rename or place them to match the paths used in the HTML before publishing.

## Project scope

This project focuses exclusively on **HTML5, CSS3 and Sass skills**, particularly responsive web design and stylesheet organisation. It does not include user authentication, course management, payment processing or other dynamic application features.

## Learning objectives

- Build a semantic landing page from scratch.
- Practise mobile-first responsive design.
- Combine Flexbox and Grid appropriately.
- Create reusable visual patterns and consistent components.
- Understand the Sass-to-CSS workflow for static website deployment.

---

**Author:** Ruben Fernandes  
**Project type:** Front-end practice / responsive website design
