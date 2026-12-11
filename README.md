# Forge — Developer workspace

A multi-file, GitHub-inspired repository dashboard prototype built with vanilla HTML, CSS, and JavaScript modules.

## Features
- Repository switcher and workspace sidebar
- Repository overview, topics, stars, watchers, and forks (demo interactions)
- Branch selector
- File tree with commit summaries
- README renderer
- Search across repositories and file names
- Issues, pull requests, Actions, Projects, Security, and Insights tab placeholders
- Create repository and add-file demo flows
- Responsive desktop and mobile layout

## Run locally
No build step or dependencies required. Serve this directory with any static web server, for example: python3 -m http.server 8000. Then open localhost port 8000.

## Important
Forge is a frontend prototype. Repository data is local demo data; Git operations, authentication, issues, pull requests, and provider sync are not connected to GitHub. The clone URL shown in the interface is illustrative, not a live repository URL.

## Structure
- index.html — application shell
- styles.css — design system and responsive styles
- src/data.js — sample repositories and data
- src/app.js — rendering and interactive behavior


## Icons
Forge uses Lucide icons from the Lucide browser bundle. The interface includes readable text glyph fallbacks if the external icon script cannot load. An internet connection is required for the CDN version.
