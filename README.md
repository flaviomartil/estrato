<div align="center">

# Estrato

**Architecture documentation in a self-contained HTML file.**

Interactive maps, guided journeys, a technical guide, and code-level evidence,
with a sober visual identity and no generator branding in the final document.

[![License: MIT](https://img.shields.io/badge/license-MIT-606e47?style=flat-square)](LICENSE)
[![Node.js 20+](https://img.shields.io/badge/node-%E2%89%A520-606e47?style=flat-square)](https://nodejs.org)
[![Runtime dependencies: 0](https://img.shields.io/badge/runtime%20dependencies-0-606e47?style=flat-square)](package.json)
[![Offline](https://img.shields.io/badge/offline-no%20network%20in%20document-606e47?style=flat-square)](#delivered-documentation)

</div>

![Real preview of the Acervo example documentation](docs/preview.png)

<div align="center"><sub>Real preview of the fictional <b>Acervo</b> example, <code>paper</code> theme.</sub></div>

---

## Language Note

**The CLI messages and the generated viewer UI chrome are in Brazilian Portuguese.** Every authored field of the JSON source (titles, summaries, descriptions, chapters, notes) may be written in any language, so the content of a generated document can read entirely in English. The `project.language` field itself is the one exception: this version validates it as `pt-BR` and rejects any other value.

## Getting Started

Requirement: **Node.js 20 or later**. No runtime dependencies, no Graphviz, no remote service, no API key, and no frontend build required.

From this extracted repository:

```bash
npm install -g .
estrato doctor
estrato build examples/plataforma.json --out demo
```

Open `demo/index.html` in a browser. The bundled `Acervo` example is fictional and includes all five map types. To run without global installation:

```bash
node bin/estrato.mjs build examples/plataforma.json --out demo --force
```

The package can also be installed from a release `.tgz` tarball:

```bash
npm install -g ./flaviomartil-estrato-0.1.0.tgz
```

**The package has not been published to npm.** Do not run `npx @flaviomartil/estrato` assuming it exists in the registry.

## Documenting a Real Repository

![Four-step workflow: scan, skill, validate, build](docs/pipeline.png)

<div align="center"><sub>The four-step workflow. Illustrative diagram, not a screenshot.</sub></div>

```bash
# 1. Inventory the codebase without executing the project
estrato scan /path/to/project --out .estrato

# 2. Install the skill in the agent workspace
estrato skill install --agent codex --project /path/to/project

# 3. Ask the agent to read the code and fill in .estrato/project.json
# See the prompt below.

# 4. Validate structure, geometry, line ranges, and hashes
estrato validate .estrato/project.json --repo /path/to/project --json

# 5. Build the documentation
estrato build .estrato/project.json --repo /path/to/project --out docs/architecture

# 6. Check the integrity of the generated bundle
estrato check docs/architecture --json
```

Ask your agent:

> Use the Estrato skill to understand this repository. Read the inventory in `.estrato`, follow the journeys in the code, and complete `project.json` with maps, technical guide, and evidence. Separate observed implementation, inferences, and proposals. Generate the documentation, inspect every view in the browser, and do not include generator branding in the output. Do not run services, migrations, or production commands.

Step 3 matters: **the scanner alone does not explain business rules**. It detects files, manifests, simple Compose blocks, and syntactic route candidates. Interpretation is done by the agent or a human reviewer. Installed dependencies do not automatically become services, and `depends_on` edges represent startup order, not network traffic.

The skill can also be installed with `--agent claude`, `--agent cursor`, or `--agent portable`. For user-home installation, pass `--global` instead of `--project`. The installer copies the skill, but does not install or authenticate third-party agents. The `estrato` executable must be available in the agent's `PATH`.

What Estrato deliberately does not do: it never executes your project, never calls a network service, and never claims that a statement is semantically true. Evidence references pin *where* and *which version* a statement came from; judging whether the statement follows from the code is a human review step.

## Delivered Documentation

```text
architecture/
├── index.html           # Complete atlas, works offline
├── architecture.json    # Editable source, no generator branding
├── GUIA.md              # Guide and map walkthrough
├── EVIDENCIAS.md        # Files, line ranges, hashes, and optional snippets
├── LEIA-ME.txt          # Reader instructions
├── verificacao.json     # Verification receipt and artifact hashes
└── diagramas/           # SVG file for each view
```

The viewer includes search by map and component, guided reading, node details, references, directed upstream/downstream reach, shortest path between two components, zoom, fullscreen, table view, and theme switching. Browser exports include SVG, PNG, JSON, and Markdown. Printing bundles maps, guide, evidence, and review notes; saving as PDF relies on browser print rather than a native CLI PDF export.

Navigation and data live inside the HTML file itself. There is no CDN, no Google Fonts, no AI calls, no analytics, no telemetry, and no automatic update checks. External connections are blocked by a Content Security Policy. Author-provided HTTPS links may open another page when clicked by the reader.

The font stack uses system fonts. Built-in themes are **paper**, **limestone**, and **graphite**, with subtle olive and green accents:

```bash
estrato build project.json --theme graphite --out docs/architecture --force
```

![The same document in the graphite theme](docs/preview-graphite.png)

<div align="center"><sub>The same document in the <code>graphite</code> theme.</sub></div>

## Map Types

![The five map types](docs/map-types.png)

<div align="center"><sub>The five map types. Illustrative diagram, not a screenshot.</sub></div>

| Type | Use |
|---|---|
| `architecture` | Components, dependencies, and explicit boundaries |
| `workflow` | Steps, branches, and outcomes |
| `sequence` | Participants, lifelines, and ordered messages |
| `dataflow` | Data sources, transformations, and sinks |
| `lifecycle` | States, transitions, and loops |

`workflow` and `dataflow` share the standard graph layout engine rather than implementing a BPMN/UML interpreter. `lifecycle` uses rounded nodes, while `sequence` uses a dedicated participant-and-message layout. Relationships must be explicitly declared in the source: the viewer never invents topology to complete a story.

## Commands

| Command | Responsibility |
|---|---|
| `init [file]` | Create a minimal project marked as a draft |
| `scan <dir>` | Create an inventory, reading guide, and structural draft |
| `validate <file>` | Check structure and layout; with `--repo`, verify files, lines, and hashes |
| `build <file>` | Render the full atlas into a dedicated directory |
| `render <file>` | Alias for `build` |
| `check <dir>` | Verify artifact hashes against the receipt |
| `import <file>` | Convert the supported v1 architecture subset from the reference format |
| `diff <before> <after>` | Compare documents by IDs and fields with a JSON receipt |
| `dev <file>` | Local live preview preserving the last valid build |
| `serve <index.html>` | Serve only the selected HTML file on loopback |
| `skill print` | Print the skill instructions |
| `skill install` | Install the skill to the chosen target |
| `doctor` | Check Node version and core package files |

Run `estrato --help` for full CLI usage. `--json` outputs structured receipts; failures exit with code `2`. `--strict` treats warnings as failures. `--force` updates only a managed output directory or the explicitly selected file; it will not wipe an arbitrary non-empty directory.

## Preview and Diff

```bash
estrato dev project.json --port 4173
estrato diff before.json after.json --out delta.json
```

The preview server binds to `127.0.0.1`, not the local network. Incomplete or invalid JSON keeps the last valid render and displays the error. The server never exposes the repository, accepts uploads, or modifies the application. Press `Ctrl+C` to stop. Saving changes to the JSON triggers a reload; changes only in referenced source files require re-validating or saving the JSON again.

`diff` compares **documents**, not runtime execution or real software impact. Differences are emitted as structured JSON; there is no graphical before/after view in this version.

## Editable Source and Evidence

The detailed contract is documented in [project-format.md](skills/estrato/references/project-format.md), and the schema is in [project.schema.json](schemas/project.schema.json).

A reference specifies a relative file path, an inclusive line range, and optionally the SHA-256 hash of the full file. Passing `--repo` resolves the real path, blocks `..` or symlink escapes, checks the line range, and detects modified files. Without `--repo`, only reference structure is checked. Without a hash, the file version is not pinned.

Code snippets are optional and authored manually; the scanner does not include them automatically. The validator does not judge whether a claim is semantically true or whether an authored snippet faithfully represents the file. Review content and secrets before sharing.

The layout engine uses deterministic layering, cycle condensation, and orthogonal routing that avoids node rectangles. Overlapping components or edges crossing through components block generation, while label congestion raises warnings. Visual quality still requires inspection: zero crossing ambiguity, parity with manual diagram editors, and globally optimal placement are not guaranteed.

## Importing an External Format

```bash
estrato import file.architecture.json --out project.json
estrato validate project.json --json
estrato build project.json --out docs/architecture
```

Import accepts `diagram_type: architecture`, `schema_version: 1`: components, relationships, some positions, groups, cards, and source references. Unsupported fields are reported. Original routes, presets, branding, grids, animations, validation data, and receipts from the source format are not preserved. Importing other diagram types fails explicitly without silent conversion.

Not implemented in this version: WebM exports, share cards, WYSIWYG editing, a Mermaid parser, natural-language generation without an external agent, autonomous semantic analysis, hosted uploads, or full interaction parity with the source format.

## Development and Verification

```bash
npm run check
npm test
npm run demo
npm pack
```

The Node test suite requires no external dependencies and covers validation, evidence checks, path security, layout, cycles, XSS protection, HTML export, package integrity, import, diff, scanner, CLI, and last-good preview. A reproducible browser QA script lives at `scripts/qa_browser.py` and requires Python + Playwright + Chromium for development only.

The CI workflow is configured for Linux, Windows, and macOS on Node 20/22. Having the workflow file does not imply it has already run on GitHub. See [VALIDACAO.md](docs/VALIDACAO.md) for the checks actually executed at release time.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
