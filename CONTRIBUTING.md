# Contributing

Thanks for helping improve Awesome React Native Skills. Every file in this repo is Markdown that an AI agent loads into its context window, so two things matter most: the content must be correct for the versions it names, and it must be dense enough to be worth the tokens.

## What to contribute

- **Fixes**: wrong or deprecated APIs, outdated versions, broken links, snippets that don't compile.
- **Updates** for a new React Native, Expo SDK or library release.
- **New references** inside an existing skill.
- **New skills** for React Native work that no existing skill covers. Open an issue first so we can agree on scope before you write it.

## Repository layout

```
.claude-plugin/
  plugin.json          # plugin manifest
  marketplace.json     # marketplace entry
skills/
  <skill-name>/
    SKILL.md           # entry point: frontmatter + index of references
    references/
      <prefix>-<topic>.md
README.md              # catalog of every skill and reference
```

## Writing a skill

### SKILL.md

```yaml
---
name: react-native-example
description: What the skill covers in one or two sentences. Use when <concrete tasks, libraries or APIs an agent can match>.
metadata:
  author: <your-github-handle>
  version: "2026.12.0"
---
```

- `name` matches the folder name, in kebab-case.
- `description` ends with a "Use when …" clause. Agents decide whether to load a skill from this line alone, so name the libraries, APIs and tasks it covers.
- `metadata.version` is the current plugin version (see [Versioning](#versioning)).

The body is an index, not a tutorial:

1. An H1 title, then a one-line blockquote with the versions the skill targets (React Native, Expo SDK, library majors).
2. Tables under `## Core References`, `## Features`, `## Best Practices` (and `## Advanced` when needed), with the columns Topic | Description | Reference.
3. Links to sibling skills where topics overlap, instead of duplicated content.

### References

Name each file `<prefix>-<topic>.md`:

| Prefix | Use for |
|--------|---------|
| `core-` | Fundamentals every user of the skill needs |
| `features-` | One API, library or capability |
| `best-practices-` | Guidance, checklists, anti-patterns, troubleshooting |
| `advanced-` | Specialized or less common setups |

Some skills use other prefixes (`reference-`, `components-`, or none). Follow whatever the skill you are editing already uses.

Reference frontmatter has exactly two fields:

```yaml
---
name: react-native-i18n-setup
description: What this reference covers, with the versions and APIs it names.
---
```

- `name` must be unique across the whole repo. Prefix it with the skill name.
- Write literal Unicode (`—`, `→`, `…`), never escapes like `\u2014`.

### Content rules

- **Name the version.** Say which release an API applies to, and which release changed it when behavior differs across versions.
- **Check primary sources.** Verify against official docs, changelogs or source code, not memory or blog posts, and link the source when it helps.
- **Snippets must run.** Include imports, use current APIs for the stated versions, and default to TypeScript.
- **Keep it dense.** Short sentences, tables over paragraphs, no introductions that restate the title.
- **Link relatively.** In-repo links use relative paths, never absolute GitHub URLs.

## Versioning

The repo uses CalVer, `YYYY.MM.PATCH`. The same version appears in:

- `.claude-plugin/plugin.json` → `version`
- `.claude-plugin/marketplace.json` → `plugins[0].version`
- every `skills/*/SKILL.md` → `metadata.version`

Don't bump versions in a contribution. Maintainers bump all of them together when cutting a release. A new `SKILL.md` uses the current version.

## Keeping the catalog in sync

- Every skill and reference is listed in `README.md`. When you add, rename or remove a file, update its table.
- A new skill also goes into the `description` of `.claude-plugin/plugin.json` and of the plugin entry in `.claude-plugin/marketplace.json`.

## Checks before opening a pull request

Run these from the repo root. Each should print nothing.

```bash
# Duplicate skill or reference names (frontmatter only)
awk 'FNR==1{fm=($0=="---");next} fm&&/^---$/{fm=0} fm&&/^name:/' $(find skills -name '*.md') | sort | uniq -d
```

```bash
# Unicode escape sequences
grep -rn '\\u[0-9a-fA-F]\{4\}' skills README.md
```

```bash
# Relative Markdown links that point to missing files
for f in README.md $(find skills -name '*.md'); do
  grep -o '\]([^)#]*\.md' "$f" | sed 's/^](//' | grep -v '^https\?:' | while read -r link; do
    [ -e "$(dirname "$f")/$link" ] || echo "$f → $link"
  done
done
```

## Commits and pull requests

- Branch from `main` with a descriptive kebab-case name, such as `fix/mmkv-v4-examples` or `feat/react-native-maps-skill`.
- Write commit messages in [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) form, in 15 words or fewer:
  - `feat`: a new skill or reference
  - `fix`: incorrect information, a broken snippet or a broken link
  - `docs`: wording, cross-links or README changes
  - `chore`: versions and manifests
- Use the skill name without the `react-native-` prefix as the scope, or `plugin` / `readme`: `fix(core): import Animated in measure() snippet`.
- Keep each commit to one logical change. A pull request can hold several commits.
- Fill in the pull request template.

## Reporting a problem

Open an issue with the skill and reference file, what is wrong, the correct behavior with a link to the source, and the versions involved.

## License

By contributing, you agree that your contributions are licensed under [GPL-3.0-or-later](LICENSE), the license of this repository.
