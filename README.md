# GTS desk

A searchable reference for SAP Global Trade Services (GTS): BADIs, RFC function modules and APIs,
SPRO configuration paths and common error messages across compliance, customs and preference management.

Single file, no build step: open `index.html`, or serve the repo with GitHub Pages.

The "Ask Claude" tab only appears when the page runs inside Claude. On a plain web host it hides itself
and the rest of the page works unchanged.

## Data

The catalog is the `DATA` array near the bottom of `index.html`. Each entry has a type (`badi`, `api`,
`cfg`, `err`), the object name, which system it lives on, areas, a description and source links.
Entries come from SAP Help, SAP datasheets, SAP Knowledge Base articles and SAP Community threads, each linked
from the entry. GTS objects differ by release, so confirm names in your system (SE18, SE37, SPRO) before
building on them.

## GTS implementation guide

`gts-guide/index.html` is an interactive guide for implementing and configuring SAP GTS, edition for SAP HANA.
It covers project scoping, SAP Activate phases, step-by-step configuration by module (including customs special
procedures), test scenarios and a go-live checklist. Progress is kept in the browser's local storage.
The screen snapshots are illustrative mock-ups with example values, not captures of a real system.
Once Pages is serving the repo it opens at `/gts-guide/`.
