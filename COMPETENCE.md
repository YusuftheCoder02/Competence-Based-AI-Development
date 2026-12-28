# Competence Registry (review draft)
 
## Scopes
 
| Scope | Question | Values |
|---|---|---|
| Experience | Have you built it? | `NONE`, `USED` (one file), `REPEATED` (several files) |
| Knowledge | Can you explain it without help? | `UNCHECKED`, `EXPLAINED`, `REBUILT` (explained and rebuilt without AI) |
| Status | May AI automate it? | `APPROVED`, `PENDING`, `REVIEW`, `REVOKED` |
 
Only Status grants permission, and only the developer sets `APPROVED`.
Scope: global. Entries apply to every project, and evidence may come from any repository under `C:\Code\SWE Roadmap`. Name the repository when adding evidence. Evidence below with no repository named is from `SWE Roadmap/HTML/Portfolio Website`, built mainly by hand, with minor AI changes disclosed in that repository's README (developer-stated). AI-changed lines do not count as evidence.
 
## HTML
 
### HTML-001 · Multi-page static site
- **Status:** APPROVED
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Allows:** pages, navigation, sections, local links, images, downloads
- **Evidence:** `index.html:1-32, 34-68, 70-94`; `about.html`, `projects.html`, `resume.html` · `30dc765`
 
HTML-002 to HTML-005 come from `YusuftheCoder02/Roadmap-Portfolio`, `index.html`, as described in its README. Lines and commits are not yet checked. Exclude AI-written sections and copied template markup before approval.
 
### HTML-002 · Semantic structure
- **Status:** PENDING
- **Experience:** USED · **Knowledge:** UNCHECKED
- **Covers:** semantic elements and landmarks, logical heading order
 
### HTML-003 · Same-page navigation
- **Status:** PENDING
- **Experience:** USED · **Knowledge:** UNCHECKED
- **Covers:** anchor links to section IDs
 
### HTML-004 · Contact form
- **Status:** PENDING
- **Experience:** USED · **Knowledge:** UNCHECKED
- **Covers:** labels, input types, native validation attributes
 
### HTML-005 · Page metadata
- **Status:** PENDING
- **Experience:** USED · **Knowledge:** UNCHECKED
- **Covers:** title, description, viewport, charset, document language
 
## CSS
 
### CSS-001 · Grid
- **Status:** APPROVED
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Allows:** column setup; two-column, sidebar, card and resume layouts
- **Evidence:** `css/style.css:108-109, 211-212`; `css/projects.css:38-39`; `css/resume.css:34-37` · `9d36bb4`
 
### CSS-002 · Flexbox
- **Status:** APPROVED
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Allows:** direction, justification, alignment, wrapping, spacing
- **Evidence:** `css/style.css:47-67, 99-124, 248-255`; `css/about.css:24-49` · `6594fe5`
 
### CSS-003 · Theme and hover
- **Status:** APPROVED
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Allows:** custom properties, hover transitions
- **Evidence:** `css/style.css:11-21, 75-77, 178-187`; `css/projects.css:187-221` · `f2c0b82`
 
## JavaScript
 
### JAVASCRIPT-001 · DOM and events
- **Status:** PENDING
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Covers:** select by ID, click listeners, UI updates
- **Evidence:** `demos/calculator/app.js:2-14, 27-68`; `demos/pizza order/app.js:2-4` · `bbab3b5`
 
### JAVASCRIPT-002 · Validation
- **Status:** PENDING
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Covers:** missing values, divide-by-zero, required selections
- **Evidence:** `demos/calculator/app.js:17-21, 51-62`; `demos/pizza order/app.js:28-36, 64-73` · `bbab3b5`
 
### JAVASCRIPT-003 · Calculation and formatting
- **Status:** PENDING
- **Experience:** REPEATED · **Knowledge:** UNCHECKED
- **Covers:** input arithmetic, tax and fees, currency format
- **Evidence:** `demos/calculator/app.js:31-60`; `demos/pizza order/app.js:28-77` · `bbab3b5`
 
## To learn
 
### CSS-004 · Responsive layout
- **Experience:** NONE · **Knowledge:** UNCHECKED
- **Covers:** media queries for mobile, tablet, desktop
 