---
name: understand
description: Deep-scans the current project to extract file structure, naming conventions, code style, util patterns, and text tags. Bakes everything into persistent memory so all future work in this project automatically follows its existing conventions. If a better approach would deviate from the project style, Claude must ask permission first, showing both the current and proposed pattern with a reason.
---

# /understand — Project Convention Scanner

Perform every step below in order. Do not skip steps. Do not infer conventions from the framework name — read the actual files.

---

## HARD CONSTRAINTS (read before starting)

- **Never write any file inside the project directory.** All output goes to Claude Code's memory directory only.
- **Never fabricate a code example.** Every example in the memory file must come from a file you actually read in this session. If you cannot find a real example, write `(not observed in codebase)`.
- **Every convention must cite its source.** Format: `// source: path/to/file.ts:42`
- **Cap at 30 source files total** across all sampling. Read the most informative ones first.

---

## Step 0 — Compute Memory Path and Check for Existing Scan

Run this exact command to get the memory directory path:

```bash
MEMORY_DIR="${HOME}/.claude/projects/$(pwd | tr '/' '-')/memory" && mkdir -p "$MEMORY_DIR" && echo "$MEMORY_DIR"
```

Note the output — this is `$MEMORY_DIR`. Every file you write goes here.

Then check if a previous scan exists:

```bash
ls "$MEMORY_DIR/project_code_style.md" 2>/dev/null && echo "EXISTS" || echo "NEW"
```

If it outputs `EXISTS`: tell the user "A previous /understand scan exists for this project. Re-running will overwrite it. Proceed? (yes/no)" — wait for confirmation before continuing.

If it outputs `NEW`: proceed immediately.

---

## Step 1 — Map the File Structure

Run both commands:

```bash
find . -type f \
  -not -path '*/node_modules/*' \
  -not -path '*/.git/*' \
  -not -path '*/dist/*' \
  -not -path '*/build/*' \
  -not -path '*/.next/*' \
  -not -path '*/coverage/*' \
  -not -path '*/__pycache__/*' \
  -not -path '*/venv/*' \
  -not -path '*/.venv/*' \
  -not -path '*/target/*' \
  | sort
```

```bash
find . -maxdepth 5 -type d \
  -not -path '*/node_modules/*' \
  -not -path '*/.git/*' \
  -not -path '*/dist/*' \
  -not -path '*/build/*' \
  | sort
```

From the output, identify:
- Directory organization pattern: feature-based? layer-based (controllers/services/repos)? domain-based? flat?
- Approximate source file count
- What kinds of files exist (ts/tsx/py/go/rs/etc.)

If source file count exceeds 200, note which top-level directories have the most files — you will prioritize reading from those.

---

## Step 2 — Identify Project Purpose and Tech Stack

Read these files in priority order (stop when you have enough to identify the stack):

1. `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml` / `pom.xml`
2. `README.md` / `readme.md`
3. `CLAUDE.md` (existing project instructions — if found, read carefully, it may already document conventions)
5. `Wiki.md` / Wiki folder
4. `docker-compose.yml` / `Dockerfile`

Extract:
- What this project does and its domain
- Main language(s) and framework(s) — be specific (NestJS not just Node; React not just JS)
- Key dependencies that shape style decisions

---

## Step 3 — Read Style and Lint Config Files

Search for and read every file below that exists. These are authoritative — they override anything you observe in source files.

```bash
find . -maxdepth 3 \( \
  -name ".eslintrc*" -o \
  -name "eslint.config.*" -o \
  -name ".prettierrc*" -o \
  -name "prettier.config.*" -o \
  -name "biome.json" -o \
  -name "biome.jsonc" -o \
  -name ".editorconfig" -o \
  -name "tsconfig*.json" -o \
  -name ".stylelintrc*" -o \
  -name "rustfmt.toml" \
\) -not -path '*/node_modules/*'
```

For each found file, read it and extract the concrete enforced rules:
- Semicolons: required or forbidden?
- Quote style: single, double, or backtick?
- Indent: tabs or spaces? how many?
- Trailing commas: all / es5 / none?
- Print width / line length limit?
- TypeScript strict mode on?
- Path aliases defined in tsconfig (`@/`, `~/`, etc.)?

---

## Step 4 — Sample Source Files

Pick files to read using this priority order. Stop when you reach 30 files total.

**Priority 1 — Read all of these if present (they set the tone for the whole codebase):**
- The main entry file (`main.ts`, `index.ts`, `app.ts`, `server.ts`, `main.py`, `main.go`)
- The root app module or router (`app.module.ts`, `App.tsx`, `routes.ts`, etc.)
- One utility/helper file from wherever utils live

**Priority 2 — Read 2–3 from each category that exists in the project:**

| Category | Examples |
|----------|----------|
| Feature/domain module | `src/users/users.module.ts`, `src/auth/auth.module.ts` |
| Service / business logic | `src/users/users.service.ts` |
| Controller / route handler | `src/users/users.controller.ts` |
| Data model / entity / schema / DTO | `src/users/user.entity.ts`, `src/users/create-user.dto.ts` |
| Repository / data access | `src/users/users.repository.ts` |
| React component | `src/components/Button.tsx`, `src/pages/Home.tsx` |
| Custom hook | `src/hooks/useAuth.ts` |
| Test file | `src/users/users.service.spec.ts` |
| Style file | `Button.module.css`, `theme.ts` |
| Config / constants file | `src/config/app.config.ts`, `src/constants/index.ts` |

**Priority 3 — Only if budget remains:**
- Additional files from underrepresented layers
- Files with unusual names that hint at project-specific patterns

When reading each file, note the file path and key line numbers of interesting patterns so you can cite them in memory.

---

## Step 5 — Extract Conventions (with real citations)

For every item below, either write a real example copied from the code with a source citation, or write `(not observed)`. Never write a generic or invented example.

### File Naming
```
Source files:    e.g., user.service.ts → kebab-case  [source: src/users/user.service.ts]
Test files:      e.g., user.service.spec.ts           [source: src/users/user.service.spec.ts]
Component files: e.g., UserCard.tsx → PascalCase      [source: src/components/UserCard.tsx]
Style files:     e.g., UserCard.module.css            [source: ...]
```

### Variable Naming
```
Local variables:  [real snippet + source]
Constants:        [real snippet + source]
Booleans:         [real snippet + source — is/has/can prefix?]
Private fields:   [real snippet + source — underscore prefix or not?]
```

### Function Style
```
Arrow vs declaration:   [show which is used where, with source]
Async pattern:          [show async/await vs .then, with source]
Error handling:         [try/catch? .catch()? Result type? with source]
Early returns:          [do they return early or nest? with source]
```

### Class / Interface / Type Style
```
Class naming:       [real example + source]
Interface naming:   [I-prefix or not? with source]
Type vs interface:  [which is preferred? with source]
DTO suffix:         [CreateUserDto or CreateUserDTO or CreateUser? with source]
Entity suffix:      [UserEntity or User? with source]
```

### Enum Style
```
Enum name:   [PascalCase? with source]
Enum values: [UPPER_SNAKE or PascalCase? with source]
```

### Import Style
```
Import order:    [third-party first? alphabetical? with source showing actual order]
Grouping:        [blank lines between groups? with source]
Barrel files:    [index.ts re-exports used? where? with source]
Path aliases:    [@/ or ~/ or relative? with source showing actual import]
```

### Export Style
```
Named vs default:  [which pattern is used? mixed? with source]
```

### Decorators (if NestJS/Angular/etc.)
```
Decorator list:  [show a real decorated class with all its decorators in order, with source]
```

### String / Text Handling
```
Quote style:          [single/double/backtick — what is used where? with source]
Template literals:    [used for interpolation? or concatenation? with source]
String constants:     [hardcoded inline or extracted to constants? with source]
i18n/translations:    [t('key')? useTranslation? key format? with source — or (not observed)]
Status/label maps:    [enum or object maps for readable labels? with source — or (not observed)]
Log format:           [logger.log('message') pattern? with source]
```

### Utils Pattern
```
Location:     [exact directory path, e.g., src/common/utils/]
Organization: [one file per concern? one big utils.ts? with source]
Style:        [exported pure functions? static class? with source]
Naming:       [date.util.ts? dateUtils.ts? helpers.ts? with source]
```

### Comments
```
JSDoc:          [on public methods? on all? none? with source]
Inline comments: [sparse? common? what triggers them? with source or (not observed)]
TODO format:    [// TODO: or // FIXME: or other? with source or (not observed)]
```

---

## Step 6 — Write Memory Files

**Safety check before writing:** confirm the memory path starts with your home directory and contains `.claude/projects/`. If it does not, stop and report an error — do not write.

### Write `project_code_style.md`

Use the Write tool to create this file at `$MEMORY_DIR/project_code_style.md`:

```markdown
---
name: project-code-style
description: Complete code style guide for [Project Name] — naming, file structure, utils pattern, text handling, and all conventions extracted by /understand on [DATE]. Read this before writing any new code in this project.
metadata:
  type: project
---

## Project: [Name]
**Stack:** [language + framework]
**Domain:** [one sentence]
**Scanned:** [YYYY-MM-DD]

## File Naming
[Filled from Step 5 — real examples with citations]

## Directory Organization
[Pattern name + diagram or example paths]

## Variable Naming
[Filled from Step 5 — real examples with citations]

## Function Style
[Filled from Step 5 — real examples with citations]

## Class / Interface / Type Style
[Filled from Step 5 — real examples with citations]

## Enum Style
[Filled from Step 5 — or (not observed)]

## Import Style
[Filled from Step 5 — real examples with citations]

## Export Style
[Filled from Step 5 — real examples with citations]

## Decorator Patterns
[Filled from Step 5 — or (not observed)]

## String / Text Handling
[Filled from Step 5 — real examples with citations]

## Utils Pattern
[Filled from Step 5 — real examples with citations]

## Comments
[Filled from Step 5 — real examples with citations]

## Enforced by Config
[List rules extracted from .eslintrc / .prettierrc / biome.json / .editorconfig]

## Unusual / Non-Default Conventions
[Anything that would surprise a developer coming from standard [framework] conventions]
```

### Write `project_style_enforcement.md`

Use the Write tool to create this file at `$MEMORY_DIR/project_style_enforcement.md`:

```markdown
---
name: project-style-enforcement
description: Feedback rule — always follow project code style from /understand scan. Ask before deviating from patterns documented in [[project-code-style]].
metadata:
  type: feedback
---

Always follow this project's established code style. See [[project-code-style]] for the documented conventions.

**Why:** The user explicitly ran /understand to lock in this project's patterns. Silently "improving" style breaks consistency across the codebase and violates their intent.

**How to apply:**
1. Before writing new code, check [[project-code-style]] for the relevant convention.
2. If your approach matches — proceed without comment.
3. If your approach would DEVIATE from a documented convention — STOP and ask once:

   > "The project uses `[documented pattern]` (e.g., from `path/to/file.ts`). I was going to use `[your approach]` because `[specific technical reason]`. Which do you prefer?"

**When NOT to ask:** Minor decisions not documented in [[project-code-style]] (e.g., a local variable name that follows the documented camelCase rule). Only ask when the deviation is from a pattern that was explicitly documented.

**One ask per task** — if the user says "use your judgment" or picks your alternative, remember that choice for the rest of the task without re-asking.
```

### Update `MEMORY.md`

First, read `$MEMORY_DIR/MEMORY.md` if it exists. Then write (or overwrite) it to include entries for both new files. Keep existing entries for other memory files — do not remove them. Each entry must be one line under 150 characters:

```markdown
- [Project Code Style](project_code_style.md) — Naming, file structure, utils, text handling, and all conventions for [Project Name], scanned [DATE]
- [Style Enforcement Rule](project_style_enforcement.md) — Ask before deviating from conventions in project_code_style.md
```

### Verify

After writing, run:

```bash
ls -la "$MEMORY_DIR"
```

Confirm `project_code_style.md` and `project_style_enforcement.md` appear in the output. If they do not, report the error — do not claim success.

---

## Step 7 — Report to User

Print this summary:

```
## /understand complete

**[Project Name]** — [domain in one sentence]
**Stack:** [language + framework(s)]
**Files scanned:** [N] source files + [M] config files

### Conventions locked in
- File naming: [pattern]
- Variables: [pattern]
- Functions: [arrow/declaration, async style]
- Imports: [order/grouping/aliases]
- Utils: [location and style]
- Strings: [quote style, i18n or not]
- Types: [TS style summary if applicable]
- Comments: [philosophy]

### Config-enforced rules
[Rules from linting/formatting config — or "(no config found, inferred from source)"]

### Non-default conventions
[Anything that would surprise an outside developer]

### Memory saved to
[full $MEMORY_DIR path]
- project_code_style.md
- project_style_enforcement.md

From now on I will follow these conventions automatically.
If I would deviate from a documented pattern, I will ask once before proceeding.
```

---

## Failure Cases

| Situation | What to do |
|-----------|-----------|
| `find` returns 0 files | Report "No source files found. Are you in the right directory?" and stop |
| Config files contradict each other | Note the conflict in memory, flag it to the user in the report |
| File is too large to read fully | Read the first 200 lines and the last 50 lines; note this in the citation |
| Convention is genuinely inconsistent across the codebase | Document both patterns and note which appears more frequently |
| Memory path computation looks wrong (doesn't contain `.claude`) | Stop and ask the user to confirm the path before writing |
| Monorepo with multiple packages | Scan each package separately; note per-package differences in one combined memory file |
