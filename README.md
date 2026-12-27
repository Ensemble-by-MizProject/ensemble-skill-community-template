# Ensemble Community Skill Template (Single Skill)

Starter repository template for publishing a single community `SKILL.md` for Ensemble, verified and sealed with `Ensemble-by-MizProject/ensemble-skillchecks-ci`.

Publishing a pack of multiple skills in one repository? Use `Ensemble-by-MizProject/ensemble-skill-community-template-bundled` instead. Writing a deep fandom mechanics or worldbuilding reference? Use `Ensemble-by-MizProject/ensemble-skill-community-descriptive-template`.

## Repository Layout

Each skill lives in its own top-level directory containing one `SKILL.md` file:

```text
.
├── .github/
│   └── workflows/
│       └── skills-ci.yml
├── dialogue-subtext-coach/
│   └── SKILL.md
├── .gitignore
├── LICENSE
└── README.md
```

## Quick Start

1. Select **Use this template** on GitHub to create a new public repository under your account.
2. Rename `dialogue-subtext-coach/` to your own lowercase skill slug (for example, `mystery-clue-tracker/`).
3. Update the YAML frontmatter and Markdown instructions inside `<your-skill-slug>/SKILL.md`:
   - Set `name` to match your folder slug.
   - Set `author` to your GitHub handle (used as the default namespace for local imports; on remote GitHub installs, Ensemble always uses your lowercased repository owner).
   - Start at `version: 1.0.0` using strict SemVer (`MAJOR.MINOR.PATCH`).
   - Set `category` and `subcategory` from the canonical Ensemble taxonomy (for example, `craft` / `prose-and-dialogue`, `canon` / `fandom-mechanics`, `lore` / `descriptive-world`, `publishing` / `html-and-accessibility`, or `utility` / `beta-and-proofing`).
   - Update `description`, `tags`, and `fandom` so users can understand when an AI agent should load the skill.
4. Update the copyright holder in `LICENSE` if you keep the MIT license.
5. Push your changes to `main`. The GitHub Actions workflow runs `Ensemble-by-MizProject/ensemble-skillchecks-ci@v1`, validates every rule, seals an immutable release tag, and publishes a GitHub Release.

## Slug, Namespace & SemVer Rules

- **Skill slugs & GitHub owner namespaces:** `2` to `64` characters, lowercase ASCII letters (`a-z`), digits (`0-9`), hyphens (`-`), or underscores (`_`), starting with a letter or digit.
- **Reserved author namespaces:** Remote repositories cannot use `community`, `local`, `ensemble`, `bundled`, `system`, or `official` as `<owner>`.
- **Strict SemVer (`version`):** Required for remote repositories and marketplace indexing. Match `MAJOR.MINOR.PATCH` (such as `1.0.0`, `1.1.0`, or `2.0.0`). Always bump `version` when changing `SKILL.md`; if a file's SHA-256 digest changes without a version bump, Ensemble warns users before updating.
- **Compact context budget:** Aim for `30` to `90` lines (under `6 KB` when possible) so smaller local LLMs can load your skill alongside chapter prose.

## Security Checks Enforced by CI

`Ensemble-by-MizProject/ensemble-skillchecks-ci@v1` blocks any `SKILL.md` that violates Ensemble's static safety checks:

- **File hygiene:** Strictly `.md`, valid UTF-8, non-empty, `<= 256 KB`, no embedded NUL bytes, no symlinks, and no `..` path traversal.
- **No invisible or emoji characters:** Blocks Unicode tag chars, variation selector smuggling, bidi Trojan Source controls, zero-width characters, and raw emojis.
- **Curated reference links only:** Unverified external links, `http://`, `www.`, `ftp://`, `file://`, `javascript:`, `data:`, and HTML links/images are blocked. Only internal Ensemble URIs (`ensemble://project/*`, `ensemble://guide/*`, and `ensemble://skills/community/<author>/<slug>`) and curated HTTPS canon/fandom reference domains (`*.fandom.com`, `*.wiki.gg`, `*.miraheze.org`, `en.wikipedia.org`, `wiki.hoyolab.com`, `www.sekaipedia.org`, `www.reddit.com`, `forums.spacebattles.com`, `www.youtube.com`, `youtu.be`) are permitted for reference citations.
- **Zero CLI or code blocks:** No fenced shell or executable code blocks, shebangs, shell prompts, CLI commands, or tool flags.
- **No prompt-override directives:** Blocks instruction overrides, approval bypasses, and data exfiltration prompts.

If you want to corroborate the built-in scan with Semgrep or Gitleaks, uncomment the `third-party-reports` and `required-scanners` options in `.github/workflows/skills-ci.yml`.

## Sealed Release Tags & Distribution

Ensemble does not install from mutable branch heads (`main`). On every passing `push` to `main` (or manual `workflow_dispatch`), `.github/workflows/skills-ci.yml`:

1. Generates a deterministic release tag: `v<base-version>-<YYYYMMDD>.<12-lowercase-hex>`.
2. Seals that tag as an annotated Git tag pointing to the exact scanned commit SHA.
3. Publishes a GitHub Release containing:
   - `bundle-manifest.json`
   - `skills-index.json`
   - `verdict-summary.md`
   - `ensemble-skills-<version-id>.sha256`
   - `ensemble-skills-<version-id>.tar.gz`
   - `ensemble-skills-<version-id>.zip`

Users can inspect and install your skill by pasting `https://github.com/<owner>/<repo>` into Ensemble (no GitHub login required). Before writing anything to disk, Ensemble verifies the sealed release tag, `bundle-manifest.json` verdict, commit SHA, and per-file SHA-256 digests.

For offline workflows, users can also import the downloaded `ensemble-skills-<version-id>.tar.gz`, `.zip`, or a standalone `.md` file that includes the required YAML frontmatter (`name`, `author`, `version`, and `description`) via **Import Local Skill** in Ensemble Desktop.

To keep `base-version` aligned with your skill updates, adjust `base-version` in `.github/workflows/skills-ci.yml` whenever you cut a new release series.

## Optional: Sharing `.er` Plugins

Skills are pure Markdown guidance files. If you want to distribute executable `.er` plugins for Ensemble, plugins must be released via GitHub Releases and verified with runtime behavioral CI using `Ensemble-by-MizProject/ensemble-plugin-scan-ci`. Start from `Ensemble-by-MizProject/ensemble-plugin-template-sample`.
