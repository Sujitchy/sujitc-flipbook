# Dadeldhura Hospital Flipbook Replica

A responsive, browser-based flipbook interface inspired by the employee appointment notice page on the Dadeldhura Hospital website.

**Reference page:** https://dadeldhurahospital.gov.np/content/86/information-related-to-the-appointment-of-employees/

> This repository documents the flipbook replica interface. Use only documents and images that you own or are authorized to publish. The actual notice PDF is not bundled; add your permitted source PDF to the project.

## Overview

Build the notice viewer with:

- **HTML5** for the page structure.
- **Tailwind CSS** for responsive layout and utility styling.
- **Vanilla JavaScript** for controls and viewer behavior.
- **StPageFlip (PageFlip)** for realistic page-turn animation.
- **PDF.js** to render PDF pages to canvases before placing them in the flipbook.

The reference page identifies the notice as **“सेवा करारमा कर्मचारी पदपूर्ती गर्ने समबन्धी सुचना”** (notice related to filling employee positions on a contract basis).

## Main features

- Two-page spread on larger screens and a single-page view on small screens.
- Realistic page-turn animation.
- Previous / next page controls.
- Page number and total-page indicator.
- Zoom in, zoom out, and fit-to-screen controls.
- Full-screen viewing.
- Download and open-original-PDF actions.
- Keyboard navigation using the left and right arrow keys.
- Loading and error states if the PDF is missing or cannot be rendered.
- Responsive layout for desktop, tablet, and mobile.

## Suggested project structure

```text
dadeldhura-hospital-flipbook/
├── index.html
├── README.md
├── public/
│   └── assets/
│       └── notice.pdf       # Add your authorized PDF here
└── src/
    ├── css/
    │   └── styles.css
    └── js/
        └── app.js
```

For a small standalone prototype, `index.html`, `styles.css`, and `app.js` can also be kept in the project root.

## Getting started

1. Clone or download this repository.
2. Add the PDF you are authorized to use as `public/assets/notice.pdf`.
3. Update the PDF URL in the JavaScript configuration if you use a different filename or folder.
4. Run the project through a local web server. Do not rely on opening `index.html` directly because PDF.js may be blocked from loading local files by browser security rules.

Example using the VS Code **Live Server** extension:

- Open the project folder in VS Code.
- Right-click `index.html`.
- Select **Open with Live Server**.

Or run a simple server from the project directory:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Dependencies

Use CDN versions or install and bundle the libraries locally:

- Tailwind CSS: https://tailwindcss.com/
- StPageFlip: https://github.com/Nodlik/StPageFlip
- PDF.js: https://mozilla.github.io/pdf.js/

For production, pin dependency versions and preferably bundle assets locally rather than relying on unpinned CDN URLs.

## Implementation notes

### 1. Load the PDF

Use PDF.js to fetch the configured PDF file and render each page to a canvas. Convert each rendered page to an image or use the canvas as the page content supplied to StPageFlip.

### 2. Initialize the flipbook

Initialize StPageFlip after the PDF pages have been rendered. Configure responsive dimensions, portrait/landscape behavior, page shadows, and flipping speed. Recalculate the viewer size when the browser viewport changes.

### 3. Connect controls

Connect the toolbar to the flipbook instance:

- Previous: turn to the previous page.
- Next: turn to the next page.
- Zoom: update the rendered page scale and refresh the viewer.
- Full screen: use the browser Fullscreen API.
- Download: link directly to the PDF file.

### 4. Mobile behavior

Use a single-page portrait layout on narrow screens. Keep controls large enough for touch input and prevent the flipbook from overflowing horizontally.

## Configuration

Keep project-specific settings in one place, for example:

```js
const FLIPBOOK_CONFIG = {
  pdfUrl: "./public/assets/notice.pdf",
  mobileBreakpoint: 768,
  minZoom: 0.75,
  maxZoom: 2,
  initialZoom: 1
};
```

Adjust the values to match the PDF and the desired viewer layout.

## Accessibility and performance

- Give icon-only buttons accessible labels (`aria-label`).
- Provide visible keyboard focus styles.
- Keep page navigation usable without a mouse.
- Show a loading indicator while PDF pages are rendered.
- Render pages at an appropriate scale; very high-resolution canvases can consume substantial memory.
- For large PDFs, render pages progressively instead of rendering every page at once.
- Provide a normal PDF link as a fallback if JavaScript or the flipbook library fails.

## Important limitations

- The replica is a front-end viewer, not a copy of the hospital's backend or content-management system.
- The original PDF is not included. Add the correct authorized PDF before expecting the viewer to display the notice.
- Exact visual matching depends on the source PDF, page dimensions, image quality, and final CSS tuning.
- Do not hotlink private or restricted documents from the reference website. Host an authorized copy in your own project.

## License and attribution

This project is an independent learning/development replica inspired by the publicly accessible Dadeldhura Hospital notice page. It is not an official hospital product and should not imply endorsement by Dadeldhura Hospital. Respect the hospital's branding, copyright, and document-use permissions.

## Reference

- Dadeldhura Hospital notice page: https://dadeldhurahospital.gov.np/content/86/information-related-to-the-appointment-of-employees/
