# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Changed

- **Code blocks wrap long lines:** a long line in a fenced code block now wraps inside the block instead of adding a sideways scroll bar, so the whole block reads without scrolling. Long unbroken runs such as file paths break where they must.

## [1.7.0] - 2026-10-28

### Added

- **D2 diagrams:**
  - A ` ```d2 ` fence (also `~~~d2`, in lists and quotes) renders as an image from a Kroki-compatible renderer that you choose.
  - [D2](https://d2lang.com) is a text language for architecture, sequence and database diagrams. GitHub and VS Code do not render it.
  - The [D2 guide](docs/d2.md) has the setup, examples with their source and pre-drawn pictures, and troubleshooting.
- **Choosing a renderer:**
  - The command **Markdown: Choose D2 Renderer** offers a local Docker container, the Kroki public service or your own URL.
  - The setting `lightweightMarkdownViewer.d2.rendererUrl` is the only new setting. It is a user setting, so a repository cannot choose where your diagrams go.
  - [d2-renderer](https://github.com/kanad13/d2-renderer) provides the Docker image and a runbook that deploys it to Google Cloud Run.
  - The [d2-architect](https://github.com/kanad13/coherent-output/tree/main/skills/d2-architect) agent skill writes D2 diagrams that this preview draws.
- **Options in the diagram:**
  - Layout, sketch style and padding go in `vars: { d2-config: { ... } }`, so the same file draws the same way everywhere.
- **When a diagram does not draw:**
  - A message and the diagram source replace it, and the diagrams around it keep working.
  - A diagram too large for a URL shows its source with a note.
  - While no renderer is set, a D2 fence stays an ordinary code block with one hint line, so documents without D2 look as before.
- **Security policy:**
  - `SECURITY.md` says how to report a vulnerability, what the preview protects, every network request it makes, and the known limits.

### Changed

- **Theme:**
  - D2 diagrams follow the VS Code theme: D2 theme 0 for light themes and Dark Mauve (200) for dark and dark high-contrast themes.
- **Edit delay:**
  - Documents with D2 wait 800 ms instead of 300 ms after an edit once a renderer is set, so the renderer is not asked after every keystroke.
- **Security policy:**
  - The Content Security Policy admits the configured renderer origin for images, and never `http:` as a whole scheme.
  - Scripts run only if they carry the render's nonce or a nonce-carrying script loads them (`'strict-dynamic'`). Before, a `<script src>` in a document that pointed at jsDelivr ran, and jsDelivr serves any npm or GitHub file. MathJax and Mermaid load as before.
  - `base-uri 'none'` and `form-action 'none'` are added, the page cancels form submits itself because VS Code's webview does not enforce `form-action`, and the page sends no `Referer`.
  - Raw HTML such as `<details>`, `<kbd>` and `<img width>` still works.
  - New tests load the real page in headless Chrome and check each of these cases.
- **Mermaid:**
  - The page loads Mermaid 12.2.0 in place of 12.1.0. The release adds an opt-in mindmap coloring option and fixes node sizing and edge routing.
- **Readme and listing:**
  - The readme leads with a features table, then install, D2, Mermaid, math, and a security and privacy section that lists every network request.
  - New screenshot of D2 source beside the drawn diagram.
  - The package description and keywords match.

## [1.6.0] - 2026-10-26

### Added

- A rewritten readme that leads with screenshots, and an example document (`examples/showcase.md`) behind them.

### Fixed

- Dollar signs in code no longer break the page. `echo $HOME $PATH` in a code span or a fenced block showed placeholder text before.
- Prices such as "costs $5 and $10" stay text instead of becoming a formula, and `\$` shows a dollar sign.
- Outline entries and heading anchors stay correct when a document has `~~~` fences, setext headings (underlined with `===`), headings in quotes or lists, or duplicate titles. A `#` line inside a `~~~` fence used to give the next real heading the wrong anchor.
- A Mermaid diagram inside a list item stays inside it.
- Images with `%20` in the path load, and `<img src="...">` tags written as HTML resolve whatever the attribute order.
- The outline sidebar works while diagrams are still loading, and one invalid diagram no longer stops the diagrams after it.

### Changed

- Anchor links such as `[see intro](#intro)` scroll to the heading. Heading anchors now follow GitHub's style (`intro`, `intro-1`), so the old `heading-intro-12` form no longer exists.
- Inline math needs no space after the opening `$` or before the closing `$`, and no digit after the closing `$`, as in Pandoc. `$ x $` with inner spaces is now text. `$$ x $$` and `$$` on separate lines still render as block math.
- Formatted headings (`## **Bold** text`) show plain text in the outline.
- Math, Mermaid, heading anchors and image paths are handled by the Markdown parser itself, not by rewriting the text before and after it.

## [1.5.0] - 2026-10-25

### Changed

- Maintenance release that checks publishing to Open VSX through the shared release workflow. The extension is unchanged.

## [1.4.3] - 2026-10-25

### Changed

- The extension is published on the Open VSX registry, for VSCodium, Cursor and other editors that do not use the Visual Studio Marketplace. It includes the fixes from 1.4.2.

## [1.4.2] - 2026-10-24

### Fixed

- Documentation links in the readme now point to the current guides, including the renamed decisions page and the new task workflows guide

## [1.4.1] - 2026-10-24

### Added

- Workspace Trust support (`capabilities.untrustedWorkspaces.supported = true`), allowing Markdown previews to function in Restricted Mode on untrusted workspaces

## [1.4.0] - 2026-10-24

### Added

- Preview follows the active Markdown editor; switching to another Markdown file updates the preview, and each file starts at the top
- Inline math (`$...$`) now renders; before, only block math (`$$...$$`) did
- Preview keeps its scroll position while you type

### Changed

- Mermaid, MathJax, and highlight.js load at exact versions (Mermaid 12.1.0, MathJax 4.1.3, highlight.js 11.12.0) instead of floating major tags
- Mermaid 12 draws diagrams with its new default look (orthogonal edges, flat styling), so existing diagrams look different
- Minimum VS Code version is 1.105 (was 1.85)
- Mermaid diagrams use the `strict` security level
- Markdown parser updated to `marked` 18.1.0
- Minimum Node version for development is 20

### Fixed

- Math and Mermaid source containing `<`, `>`, or `&` no longer breaks the page; heading text in the outline is escaped
- A `$` inside a Mermaid diagram label no longer corrupts the diagram
- Text such as `{{CONTENT}}` in a heading can no longer displace the page content
- The outline sidebar and syntax highlighting keep working when the Mermaid library cannot be loaded
- Closing the preview while an update is pending no longer raises an error notification
- Security: build-tool dependency advisories resolved (`npm audit` reports 0)

## [1.3.1] - 2026-03-13

### Fixed

- Replace custom SVG command icon with built-in `$(eye)` codicon for correct rendering in dark and high-contrast VS Code themes
- Remove redundant `activationEvents` entry (VS Code auto-generates from contribution declarations)

## [1.3.0] - 2026-02-15

### Added

- Dark theme support: preview now adapts to VS Code light, dark, and high-contrast themes automatically
- Mermaid diagrams and syntax highlighting themes switch with the VS Code theme
- Preview re-renders automatically when you change your VS Code color theme

### Changed

- All CSS uses VS Code theme variables for consistent appearance across themes

## [1.2.0] - 2026-02-07

### Added

- Heading hierarchy indicators: pound-sign prefixes (#, ##, ###) show heading level at a glance in the TOC sidebar
- Collapsible TOC sections: headings with children can be expanded/collapsed via disclosure triangles, collapsed by default for a clean outline view
- Auto-expand: scrolling to a heading inside a collapsed section automatically reveals it in the TOC

### Changed

- TOC generation rewritten from iterative level-tracking to recursive tree-based algorithm for proper parent-child relationships

## [1.1.0] - 2026-02-02

### Added

- Azure DevOps compatibility: Mermaid diagrams now render with both triple-colon (:::) and backtick (```) syntax
- This makes the extension the only VS Code markdown previewer that natively supports both GitHub-style and Azure DevOps-style Mermaid notation, enabling portable documentation across platforms

### Changed

- Enhanced documentation with Azure DevOps compatibility details

## [1.0.5] - 2025-11-09

### Added

- Collapsible table of contents sidebar for document outline navigation
- Hamburger button (☰) at top-right to toggle sidebar visibility

### Changed

- Sidebar now slides in from right side (improved UX consistency)
- Simplified TOC link styling (uniform font size, left-border active indicator)
- Improved button styling for better light/dark theme compatibility

### Fixed

- Fixed heading extraction to ignore code block comments (# symbols in bash code)
- Fixed active state conflict when clicking outline items during scroll

## [1.0.4] - 2025-11-07

### Changed

- Version bump and marketplace release

## [1.0.3] - 2025-11-07

### Fixed

- Synced package-lock.json version with package.json (was outdated at v0.4.0)
- Removed duplicate files with case sensitivity issues (ARCHITECTURE.md/architecture.md)
- Fixed documentation references and link formats across all markdown files

### Changed

- Updated documentation metrics to reflect actual code size (~51 KB, ~677 lines)
- Renamed ARCHITECTURE.md to architecture.md for consistency
- Enhanced development.md with comprehensive code standards, JSDoc guidelines, and common pitfalls section
- Standardized all documentation links to use lowercase filenames
- Updated dependencies (marked@16.4.2, eslint@9.39.1, @types/node@24.10.0)

## [1.0.2] - 2025-11-04

### Added

- Document outline with interactive TOC sidebar for easy navigation
- Auto-scrolling TOC that keeps the current section visible as you read
- Click-to-scroll navigation in TOC for quick jumping between sections
- Proper heading hierarchy display in the table of contents

### Changed

- Improved preview layout with fixed sidebar navigation
- Enhanced user experience with smooth scroll tracking

### Fixed

- Fixed heading anchor link generation

## [1.0.1] - 2025-11-02

### Added

- Lightweight Markdown preview (single runtime dependency: `marked`)
- Full Mermaid diagram support (flowcharts, sequences, state diagrams, etc.)
- MathJax equation support (inline and display math)
- Live preview updates as you type
- Real-time syntax highlighting for code blocks
- Privacy-friendly (no tracking, no data collection)
- Content Security Policy for secure script execution
- Support for all standard Markdown elements (headings, lists, tables, blockquotes)
- Image path resolution for both relative and absolute paths
