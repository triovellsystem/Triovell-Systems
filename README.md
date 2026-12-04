# Triovell Systems / Atlas

Private product preview — static HTML, CSS, JavaScript. No package manager, server, framework, or API credentials needed.

## Open and deploy
Open `index.html` after extracting all files, or use a local static server (`python -m http.server 8000`). For GitHub Pages, upload the **contents** of this folder to the repository root, select the deployment branch and root directory, and optionally configure `triovell.com` in Pages settings once DNS is ready. The hash-based navigation works on project subpaths. Do not publish the private preview without approval and verification of public claims.

## V1.1 visual revision
Rounded capsule navigation and portal control; removed arrow glyphs throughout the UI.

## Functions
- Cinematic entrance, About panel, and portal navigation.
- Atlas Explorer: three fictional reference systems, graph traversal, selected entity details, zoom/pan.
- Inspector: local evidence records, condition and dependency display.
- Impact: set any condition to satisfied, failed or unknown; upstream propagation through local dependency relationships.
- Policy Studio: required conditions, unknown-evidence behavior, propagation toggle, named policy export.
- Developer: local dependency manifest and policy result, JSON export and clipboard copy.

## Data and implementation boundaries
All system names, conditions and relationships are fictional reference data. The frontend computes outcomes locally; no blockchain, real attestation verification, remote API, registry, token connection, or smart contract enforcement is implemented. The integration contract and manifest schema are proposals. Data resets on reload; exported JSON can be retained externally. No market pricing is required. The background is the user-supplied human-free landscape (back website.webp); branding is composited separately. The supplied original logo is preserved in `assets/original-logo.webp`; `mark.png` is its white silhouette with black background removed for interface use. Motion is CSS-based, not physical water or foliage simulation.

## Files
`index.html` — semantic interface and app shell
`styles.css` — visual design, responsive layout and motion
`app.js` — reference datasets, graph, state, policy evaluation and export
`assets/` — local visual resources

## Test coverage
Chromium desktop (1440×900) and mobile viewport (390×844): tested navigation, graph selection and zoom, evidence selection, failure propagation, policy changes, JSON export, system switching, About panel, runtime errors and horizontal overflow using an inlined equivalent of the source. Local file and HTTP navigation were blocked by the testing environment; public GitHub Pages deployment has not been tested.

## V1.2
Scrollable homepage with thesis and Atlas directory. About and Scroll to Discover navigate to the section below the cinematic entrance. Mobile graph permits native vertical scrolling; desktop drag and zoom buttons remain available.

## V1.3
New original generated botanical and forest-reflection scene assets; hero artwork unchanged. All Atlas tools remain local reference-data interactions.

## V1.4
Atlas redesigned as a botanical landscape workspace with a horizontal capsule tool dock, animated dependency pulses and flowing evidence signals. The root logo resolves from the existing brand image so it also works in standalone HTML. Reduced motion is respected. All data and evaluations remain local reference data.


## V1.5 updates
- Removed circular center treatment from the root graph node.
- Added X field (@TriovellSystems) to the Atlas info panel.
- Added CA field placeholder to the Atlas info panel.

V1.6 fixed: removed only the portal ring and dot; added project X link and blank CA field to the landing navigation. Standalone HTML includes all assets.


## V1.7
CA opens a shared contract address dialog from homepage, footer and Atlas. Set `PROJECT_CA` in app.js only after verifying the official address; copying is disabled until then. X remains an external link.

## V1.8
X links use the X mark only, opening the official profile in a new tab. CA uses an anchored non-modal popover with copy icon and outside-click/Escape dismissal.
