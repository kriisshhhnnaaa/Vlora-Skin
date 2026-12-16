# VLORA Skin

![VLORA Skin visual identity](docs/portfolio/banner.svg)

**A boutique skincare storefront exploring editorial design through pure HTML and CSS.**

> **Project status:** Partially recovered static website. Eight archived source files are available. Some original assets and linked pages may be missing. Checkout and contact interfaces are demonstrations, not operational commerce services.

## Overview

VLORA Skin is a fictional skincare brand website created as an exercise in frontend development, visual communication and multi-page website organization. The project explores how a sophisticated retail experience can be expressed using fundamental web technologies without relying on JavaScript frameworks or a complex application infrastructure.

The visual identity combines dark plum surfaces, muted mauve accents and soft pink typography. The intended result is a distinctive editorial storefront that balances product discovery with a consistent brand atmosphere. Rather than using the bright white presentation common to many skincare shops, VLORA explores a darker, more intimate aesthetic.

The project is particularly useful as a study of the relationship between semantic page structure and reusable CSS. Each page has a different purpose, but navigation, typography, spacing and product presentation should remain recognizable throughout the experience.

## Project objectives

The primary objective was to create a coherent multi-page website using HTML and CSS alone. This constraint encourages careful attention to document structure, hyperlinks, layout and the browser's native capabilities. It also makes the project approachable for students learning how websites work before introducing application frameworks.

A second objective was to develop a recognizable fictional brand. The storefront should communicate a consistent personality through its colour palette, product cards, headings and navigation. Individual pages should feel like parts of the same website rather than unrelated design exercises.

The third objective was to explore a conventional shopping journey in a static environment. Visitors can discover product categories, explore featured items and navigate towards a demonstration checkout. The project does not attempt to simulate a functioning payment gateway or represent a real skincare business.

## Recovered project structure

| File | Purpose |
| --- | --- |
| index.html | Main storefront and brand introduction |
| about.html | Brand information |
| shop.html | Product browsing |
| categories.html | Product category presentation |
| bestsellers.html | Featured product collection |
| checkout.html | Demonstration checkout interface |
| contact.html | Contact information and interface |
| style.css | Shared visual styling |

The repository contains recovered archived source rather than a newly generated replacement. Preserving these files makes it possible to inspect the original approach to page construction and styling. Some references to images, stylesheets or additional pages may require repair before the complete experience can be viewed as intended.

## Visual identity

![VLORA Skin design palette](docs/portfolio/palette.svg)

The original palette was developed around five complementary colours:

| Colour | Hexadecimal | Intended use |
| --- | --- | --- |
| Deep plum | #16131F | Primary background |
| Soft blush | #F0D9E4 | Light text and highlights |
| Muted mauve | #C1A0AC | Accent elements |
| Charcoal violet | #4A3F4B | Secondary surfaces |
| Dusty rose | #806C79 | Supporting visual details |

The design uses contrast between dark backgrounds and softer foreground elements to establish hierarchy. Editorial headings can provide character while smaller supporting text communicates practical product information. Consistent margins and spacing help prevent the darker composition from becoming visually crowded.

Product photography is intended to support the brand through controlled lighting, simple backgrounds and consistent framing. Original photography has not been fully recovered. Any future replacement imagery should be licensed appropriately or clearly identified as concept artwork.

## Website navigation and customer journey

![Storefront workflow](docs/portfolio/workflow.svg)

The landing page introduces the fictional brand and provides routes into the catalogue. Category and bestseller pages offer alternative ways to discover products. The shop page brings the collection together, while the about and contact pages provide supporting brand information.

A visitor should be able to understand their location within the website and return to the main catalogue without relying on browser history. Shared navigation is therefore an important part of the design. Links should use meaningful labels and point to existing documents.

The checkout page illustrates how a retail interface might organize customer and order information. Because the website is static, this interface should not be interpreted as evidence of a functioning cart, inventory system or payment service. A demonstration should make its limitations clear and should not request real payment credentials.

## Technical approach

HTML provides the document structure and native navigation between pages. CSS is responsible for the visual presentation, including layout, typography, colours and responsive adjustments. The recovered project does not require a frontend framework or package installation.

A shared stylesheet is intended to reduce duplication across pages. Common rules can define typography, navigation, buttons, cards and footer elements. Page-specific rules should be scoped carefully so that an adjustment to one layout does not unexpectedly affect another.

Semantic elements such as headers, navigation regions, main content and footers can make the documents easier to understand and maintain. Meaningful heading levels help both readers and assistive technologies identify the structure of each page. Native hyperlinks provide reliable navigation without requiring custom event handlers.

CSS Grid and Flexbox are appropriate tools for a future restoration of responsive product layouts. Grid can organize catalogue cards, while Flexbox can align smaller groups of controls and navigation items. These are recommended implementation patterns, not a claim that every recovered page already uses them consistently.

## Running locally

Download or clone the repository, then open the recovered index.html file in a modern browser. No package manager or compilation step is required for the available static source.

For a local HTTP preview, a machine with Python installed can run the following command from the repository directory:

```sh
python -m http.server 8000
```

Open localhost on port 8000 in a browser. Serving the files over HTTP can help identify broken relative references and differences from opening individual files directly.

The current archive may not display every image or linked page correctly. Missing resources should be restored or replaced with clearly documented alternatives. No fresh browser test has been performed as part of this documentation update.

## Responsive design and accessibility

A skincare storefront should remain readable and navigable on phones, tablets and desktop screens. Product cards need enough space for names and descriptions, while navigation should adapt without obscuring important links. Images should scale within their containers rather than forcing horizontal scrolling.

The dark palette requires particular attention to text contrast. Muted accent colours may work well for decoration but should not automatically be used for small text. A future accessibility review should evaluate actual foreground and background combinations.

Keyboard users should be able to navigate all available links and native form controls. Focus indicators should remain visible. Images that convey product information need meaningful alternative text, while purely decorative imagery can use empty alternative text where appropriate.

Form fields should have associated labels and clear instructions. Because the current checkout and contact experiences are demonstrations, they should not imply that entered information has been transmitted successfully.

## Restoration and quality assurance

The recovered archive should be reviewed systematically before it is described as a complete website. Start by checking every relative link and stylesheet reference. Restore missing images using authorized assets and confirm that filenames match their references, including case differences that may matter on hosting platforms.

Next, inspect each page at narrow and wide viewport sizes. Check for overflowing text, clipped product cards, inconsistent navigation and unreadable colour combinations. Validate HTML structure and review the shared stylesheet for duplicated or conflicting declarations.

A future restoration should preserve the original HTML and CSS constraint unless the project scope is explicitly changed. Introducing a framework solely to repair a static website would obscure the educational purpose of the original implementation.

## Development roadmap

1. Audit the eight recovered files and identify missing dependencies.
2. Restore authorized brand and product imagery.
3. Repair navigation and stylesheet references.
4. Verify consistent responsive layouts across all pages.
5. Review keyboard accessibility, contrast and form labelling.
6. Capture genuine screenshots after the restored website has been tested.
7. Document any remaining differences from the original project.

## Limitations and provenance

VLORA Skin is a fictional brand and educational frontend project. The repository contains partial original source, not a verified production storefront. No skincare efficacy claims, real customer transactions, payment processing or backend integration are established. Existing illustrations communicate visual direction rather than authenticated screenshots.

---

Project by Chaital Srivastava.
