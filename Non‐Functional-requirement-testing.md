# Test
Due to the small scale of this web system, manual tests are sufficient.
## [Browser compatibility Test Table](https://github.com/marleneibrus/EEVR-Conference-Event-Organizer/wiki/Non%E2%80%90Functional-requirements#browser-compatibility)
Testing browser compatibility with all major browsers (Chrome, Firefox, Edge, Safari).
| Test Case ID | Test Case Description | Chrome (Version 131.0.6778.140 (Official Build) (arm64) | Firefox (Version 133.0) | Edge (Version 130.0.2849.108) | Safari (Version 17.6 (19618.3.11.11.5)) | Comments/Issues |
|---|---|---|---|---|---|---|
| TC-01 | Verify the homepage layout | Pass | Pass | Pass | Pass | No Issues |
| TC-02 | Verify Image rendering | Pass | Pass | Pass | Pass | No issues |
| TC-03 | Verify navigation menu | Pass | Pass | Pass | Pass | No issues |
| TC-04 | Verify form submission | Pass | Pass | Pass | Pass | No issues |

## [Responsive Design Test Table](https://github.com/marleneibrus/EEVR-Conference-Event-Organizer/wiki/Non%E2%80%90Functional-requirements#responsive-design)
| Test Case ID | Test Case Description | Devices/Screen Sizes | Test Steps | Expected Result | Pass/Fail | Comments/Issues |
|---|---|---|---|---|---|---|
| TC-01 | Verify homepage layout on mobile devices | Mobile (360x640, 375x667) | 1. Open the homepage in Chrome DevTools. 2. Set viewport to mobile size. 3. Check text, images, and buttons. | Layout should fit screen size, no horizontal scrolling, text should be legible. | Pass | No issues |
| TC-02 | Test navigation menu on small screens | Mobile (375x667) | 1. Open homepage in mobile view. 2. Click hamburger menu. 3. Verify menu opens and links work. | Hamburger menu should open, links should be functional. | Pass | No issues |
| TC-03 | Check layout on tablet landscape orientation | Tablet (768x1024 landscape) | 1. Open the website in tablet landscape mode. 2. Verify the layout adjusts correctly. 3. Check for any content cut-off or misalignment. | Content should adjust to landscape orientation, no overlapping. | Pass | No issues |



