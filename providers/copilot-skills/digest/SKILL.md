---
name: "digest"
description: "Generate a self-contained HTML explainer for a commit, range, branch, PR, or uncommitted work: CodeRabbit-style summary, changes table, diagram, review effort and notes, plus annotated code."
argument-hint: "[<ref> | <a>..<b> | --branch [name] | --pr <n> | --wip] [--brief] [--out <path>] [--no-open] [focus/audience]"
disable-model-invocation: true
---

Turn a commit (or a range, branch, PR, or uncommitted work) into a single, self-contained HTML page that explains — visually and in plain language — what changed in the codebase, why, which new concepts and implementations it introduces, and how the pieces fit together.

The user's request is the text that accompanies this skill's invocation.

## Instructions

The goal is **understanding**, not a prettier `git show`. A reader who has never seen this code should finish the page knowing: what problem was solved, what the new ideas are, where the important code lives, and what behaves differently now.

The page reads like a code-review bot's PR summary (CodeRabbit style): a scannable top half — categorized summary, short walkthrough, a changes table, a diagram, a review-effort score, review notes and checks — and the depth (annotated code, concepts, file map) folded into collapsible panels below. Someone with two minutes reads the top; someone reviewing expands the rest.

### 1. Resolve the target

Parse the arguments. Everything is optional; with no target, digest `HEAD`.

| Argument | What gets digested |
|----------|--------------------|
| *(none)* / `<ref>` | One commit: `HEAD`, a SHA, a tag, `HEAD~2`, … |
| `<a>..<b>` | Every commit in the range, as one combined change |
| `--branch [<name>]` | Everything on `<name>` (default: current branch) since it diverged from the default branch: `$(git merge-base origin/<default> <name>)..<name>` |
| `--pr <number>` | A pull request — `gh pr view <n> --json title,body,commits,baseRefName,headRefName,author,url` and `gh pr diff <n>` (GitHub only; if `gh` is missing, ask for a range instead) |
| `--wip` | Uncommitted work: `git diff HEAD` plus untracked files (`git ls-files --others --exclude-standard`) |
| `--out <path>` | Write the HTML here instead of the default location (step 6) |
| `--no-open` | Don't open the page in a browser when done |
| `--brief` | A short page: only the sections marked ★ in step 4 |
| *other free text* | Extra focus or audience, e.g. "for a new teammate", "focus on the auth flow" — let it shape emphasis and tone |

Verify the target resolves (`git rev-parse --verify <ref>^{commit}`, or that the range/branch/PR is non-empty). If it doesn't, say so and stop.

For the default branch (needed by `--branch`): `git symbolic-ref --short refs/remotes/origin/HEAD` (strip `origin/`), falling back to `main` / `master`.

### 2. Gather the raw material

Run in parallel where possible. For a single commit `<ref>`:
- `git show -s --format='%H%n%h%n%an%n%ae%n%aI%n%s%n%n%b' <ref>` — metadata and full message
- `git show --stat --summary --format= <ref>` — files, renames, mode changes
- `git show --numstat --format= <ref>` — exact +/- per file
- `git show --format= <ref>` — the full diff
- `git branch --contains <ref> --format='%(refname:short)' | head -5` and `git describe --tags --contains <ref> 2>/dev/null` — where it landed

For a range/branch, use `git log --format='%h %s' <range>` for the commit list and `git diff --stat`, `git diff --numstat`, `git diff <range>` for the combined change.

**Read beyond the diff.** A diff alone rarely explains itself:
- For each meaningfully changed file, read the surrounding code **at the new revision** (`git show <ref>:<path>`, or the working tree for `--wip`) so you understand what the changed lines sit inside.
- For modified or deleted logic, read the **old revision** too (`git show <ref>^:<path>`) so "before vs after" is accurate.
- Follow call sites of new or changed functions (`git grep -n <symbol> <ref>`) to see how they're used.
- Check for linked context: issue/PR references in the message (`#123`, ticket keys), and — on GitHub — the PR that merged the commit (`gh pr list --state merged --search <sha> --json number,title,body,url`). Use its description for the *why* if present.

**Large diffs** (roughly >1500 changed lines): don't read everything line by line. Use the numstat to rank files, read the top files closely, skim the rest. Treat lockfiles, generated code, vendored deps, snapshots, and minified assets as noise — list them in the file map as *generated / vendored* and don't explain them.

### 3. Understand before writing

Work out, and keep notes on:

1. **Intent** — the problem or goal. Prefer stated reasons (commit body, PR description, linked issue). If you have to infer it, say so on the page ("Likely intent: …").
2. **Change themes** — group the diff into 2–8 *logical* changes (e.g. "New retry policy", "Config plumbing", "Tests"), not one entry per file. Order them so a reader builds understanding: foundations (new types, data models, helpers) before the things that use them.
3. **Concepts** — every idea a reader needs to follow the change: domain terms, design patterns, libraries/APIs newly used, protocols, algorithms. Include concepts that existed already but are central to understanding this change. Skip trivia.
4. **New implementations** — new modules, classes, functions, endpoints, CLI flags, config keys, DB tables/migrations, env vars, dependencies.
5. **Behavior change** — what a user/caller/operator observes differently. Before vs after.
6. **Flow** — how data or control moves through the touched parts, and where the new pieces plug in. This becomes the diagram.
7. **Impact** — breaking changes, migrations, performance, security, new failure modes, test coverage added (or missing), follow-ups / TODOs left in the code.
8. **Summary categories** — sort the changes into release-note categories: *New Features*, *Bug Fixes*, *Breaking Changes*, *Refactor*, *Performance*, *Security*, *Documentation*, *Tests*, *Chores* (build, CI, deps). One short bullet per change, written for the person affected ("Models from non-Bedrock providers now validate…"), not as a file list. Skip empty categories.
9. **Review effort** — a 1–5 score with a one-line reason: 1 *Trivial* (mechanical, under ~50 lines), 2 *Simple*, 3 *Moderate* (several files, some logic), 4 *Complex* (cross-cutting or subtle logic), 5 *Critical* (security, data migration, concurrency, public API break). Add a rough reading time (~5 / 15 / 30 / 60 / 90+ min).
10. **Review notes** — what a reviewer should look at: likely bugs, risky edge cases, behavior changes the message doesn't mention, missing tests, stale comments/docs, leftover TODO/debug code. Each gets a severity (`critical` / `major` / `minor` / `nitpick` / `info`), a title, a `file:line` location and 1–3 sentences. Only flag what you can point to in the code; write "possibly" when you haven't verified it. Up to ~8, most severe first. A suggested fix is optional and must be labelled as a suggestion.
11. **Checks** — a quick pass / warn / fail list: tests cover the change, docs updated, breaking changes called out, intent stated (message/PR/issue), no leftover debug/TODO. One line of evidence each.

**Accuracy rules:**
- Every claim must be grounded in the diff, the code, the commit message, or linked PR/issue text. Never invent motivation, metrics, or behavior.
- Code snippets are quoted **exactly** from the repo. You may trim: keep the relevant lines and mark gaps with a comment in the snippet's language (`// …`, `# …`). Never "clean up" or paraphrase code inside a snippet.
- Use real file paths and symbol names.

### 4. Plan the page

Sections, in order (with `--brief`, only those marked ★):

| # | Section | Content |
|---|---------|---------|
| ★ | **Header** | Plain-language headline (not the raw commit subject), the subject in mono, meta pills (type, short SHA / range, author, date, branch/tag), and a stat strip: files, `+additions`, `−deletions`, review effort (score meter + label) |
| ★ | **Summary** | Release-note bullets grouped under category labels (step 3 item 8). Open with a one-sentence TL;DR in plain language |
| ★ | **Walkthrough** | 1–2 short paragraphs: the problem (or "Likely intent: …" if inferred), the approach, and what behaves differently now. No code |
| ★ | **Changes** | Table, one row per change theme (2–8, foundations first): *Cohort / Files* (theme title, category label, file chips) and *Summary* (2–3 sentences). Each title links to its deep-dive panel |
| ★ | **Diagram** | Mermaid. Prefer a `sequenceDiagram` when the change is about a runtime interaction (who calls whom); otherwise a `flowchart TD` with new / changed / removed nodes marked `:::added` / `:::changed` / `:::removed`. ≤ ~12 participants/nodes; two diagrams if there are two stories. One-sentence caption |
| | **Before → After** | Two columns of behavior bullets. Skip for pure refactors with no observable change |
| ★ | **Review effort** | The 1–5 meter, label, reading time and the one-line reason (step 3 item 9) |
| | **Review notes** | Collapsible findings, most severe first (step 3 item 10). Critical/major open by default, the rest closed |
| | **Checks** | Pass / warn / fail rows (step 3 item 11) |
| | **Deep dive** | One collapsible panel per change theme (`id="change-N"`), first one open: what and why, then 1–3 snippets — new code as a highlighted block, modified code as a diff hunk or before/after split — and numbered notes on the important lines |
| | **Key concepts** | Compact cards: name, 1–3 sentence explanation, why it matters *here*. 2–6 cards |
| | **New implementations** | Table: symbol, kind, file, purpose |
| ★ | **Files** | Every changed file grouped by directory (collapsible): status (A/M/D/R), +/- bar, one-line role. Generated/vendored files in their own closed group |
| | **Commits** | Ranges/branches/PRs only: short SHA + subject |

Omit a section rather than padding it — e.g. no "Key concepts" for a typo fix, no "Review notes" if there's nothing real to say. Scale depth to the change: a one-line fix gets a short page. Keep prose short everywhere — bullets and tables over paragraphs.

### 5. Write the HTML

Write **one self-contained file** using the template below. Fill in the `<!-- … -->` slots, delete sections you're omitting, and repeat components as needed. Keep the CSS and JS as given (you may add small CSS rules if a change genuinely needs them).

Rules:
- **Escape HTML** in everything you insert: inside code, diffs, and Mermaid labels, `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`. Unescaped generics or JSX will break the page.
- Code blocks: `<pre><code class="language-<lang>">…</code></pre>` with the right highlight.js language (`typescript`, `python`, `go`, `rust`, `java`, `bash`, `yaml`, `json`, `sql`, `css`, `xml` for HTML/JSX, …).
- Diff hunks: `<pre class="diff">…</pre>` containing raw unified-diff lines (`@@`, `+`, `-`, space-prefixed context). The page colors them; don't add spans yourself.
- Before/after: the `.split` component with two code blocks.
- Mermaid: put the diagram source in `<pre class="mermaid">`. Quote node labels that contain punctuation: `A["parse(config)"]`. For flowcharts include the three `classDef` lines from the template; sequence diagrams don't need them.
- Every snippet sits in a `<figure class="snippet">` whose `<figcaption>` names the file (and line range when useful).
- Category labels: `<span class="label feat|fix|breaking|refactor|perf|security|docs|test|chore">`. Severities: `<span class="sev critical|major|minor|nitpick|info">`. Check status: `<span class="st pass|warn|fail">`. Effort meter: five `<i>`, the first N with `class="on"`.
- No emoji — the labels, colors and meters carry the visual cues.
- Write for a smart reader new to this code: short sentences, concrete nouns, define terms on first use (or link to the concept card with `<a href="#concept-<id>">`).
- The `<title>` is `Digest · <short headline>`.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Digest · <!-- short headline --></title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.min.js"></script>
<style>
:root {
  --bg: #f6f8fa; --surface: #ffffff; --surface-2: #f6f8fa; --border: #d1d9e0; --border-soft: #e7ecf0;
  --text: #1f2328; --muted: #59636e; --accent: #0969da; --accent-soft: #ddf4ff;
  --add: #1a7f37; --add-bg: #dafbe1; --del: #cf222e; --del-bg: #ffebe9; --chg: #9a6700; --chg-bg: #fff8c5;
  --purple: #8250df; --purple-bg: #fbefff; --orange: #bc4c00; --orange-bg: #fff1e5; --teal: #1b7c83; --teal-bg: #d8f5f5;
  --code-bg: #f6f8fa; --k: #cf222e; --s: #0a3069; --c: #6e7781; --n: #0550ae; --f: #8250df; --t: #953800;
  --shadow: 0 1px 2px rgba(31, 35, 40, .06), 0 1px 3px rgba(31, 35, 40, .04);
  --mono: ui-monospace, "JetBrains Mono", "SF Mono", Menlo, Consolas, monospace;
  --sans: "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --radius: 12px;
}
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {
  --bg: #0d1117; --surface: #151b23; --surface-2: #1c232c; --border: #30363d; --border-soft: #262c34;
  --text: #e6edf3; --muted: #9198a1; --accent: #4493f8; --accent-soft: #132339;
  --add: #3fb950; --add-bg: #12261e; --del: #f85149; --del-bg: #2a1619; --chg: #d29922; --chg-bg: #272115;
  --purple: #ab7df8; --purple-bg: #231a35; --orange: #f0883e; --orange-bg: #2c1b10; --teal: #39c5cf; --teal-bg: #0f2a2c;
  --code-bg: #0d1117; --k: #ff7b72; --s: #a5d6ff; --c: #8b949e; --n: #79c0ff; --f: #d2a8ff; --t: #ffa657;
  --shadow: none;
} }
:root[data-theme="dark"] {
  --bg: #0d1117; --surface: #151b23; --surface-2: #1c232c; --border: #30363d; --border-soft: #262c34;
  --text: #e6edf3; --muted: #9198a1; --accent: #4493f8; --accent-soft: #132339;
  --add: #3fb950; --add-bg: #12261e; --del: #f85149; --del-bg: #2a1619; --chg: #d29922; --chg-bg: #272115;
  --purple: #ab7df8; --purple-bg: #231a35; --orange: #f0883e; --orange-bg: #2c1b10; --teal: #39c5cf; --teal-bg: #0f2a2c;
  --code-bg: #0d1117; --k: #ff7b72; --s: #a5d6ff; --c: #8b949e; --n: #79c0ff; --f: #d2a8ff; --t: #ffa657;
  --shadow: none;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; scroll-padding-top: 72px; }
body { margin: 0; background: var(--bg); color: var(--text); font: 15px/1.6 var(--sans); -webkit-font-smoothing: antialiased; }
a { color: var(--accent); text-decoration: none; } a:hover { text-decoration: underline; }
code, pre { font-family: var(--mono); font-size: 13px; }
:not(pre) > code { background: var(--surface-2); border: 1px solid var(--border-soft); padding: .1em .4em; border-radius: 6px; font-size: .86em; }
p { margin: 0 0 12px; } p:last-child { margin-bottom: 0; } .muted { color: var(--muted); }
ul { margin: 0; padding-left: 20px; } li { margin: 3px 0; }

/* top bar */
.topbar { position: sticky; top: 0; z-index: 10; background: color-mix(in srgb, var(--bg) 85%, transparent); backdrop-filter: blur(8px); border-bottom: 1px solid var(--border); }
.topbar .in { max-width: 1040px; margin: 0 auto; padding: 10px 24px; display: flex; align-items: center; gap: 18px; }
.brand { font-weight: 700; letter-spacing: -.01em; display: flex; align-items: center; gap: 8px; white-space: nowrap; }
.brand::before { content: ""; width: 10px; height: 10px; border-radius: 3px; background: linear-gradient(135deg, var(--accent), var(--purple)); }
.topbar nav { display: flex; gap: 2px; overflow-x: auto; flex: 1; scrollbar-width: none; }
.topbar nav a { color: var(--muted); font-size: 13.5px; padding: 5px 10px; border-radius: 8px; white-space: nowrap; }
.topbar nav a:hover { background: var(--surface-2); text-decoration: none; color: var(--text); }
.topbar nav a.active { background: var(--accent-soft); color: var(--accent); font-weight: 600; }
.btn { background: var(--surface); color: var(--muted); border: 1px solid var(--border); border-radius: 8px; padding: 5px 10px; font: 500 13px var(--sans); cursor: pointer; white-space: nowrap; }
.btn:hover { color: var(--text); border-color: var(--muted); }

/* page */
.wrap { max-width: 1040px; margin: 0 auto; padding: 32px 24px 96px; }
.hero { margin-bottom: 28px; }
.eyebrow { font-size: 12px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
h1 { font-size: clamp(26px, 3.6vw, 34px); line-height: 1.2; letter-spacing: -.022em; margin: 6px 0 8px; }
.subject { font-family: var(--mono); font-size: 13px; color: var(--muted); margin-bottom: 14px; }
.meta { display: flex; flex-wrap: wrap; gap: 6px; }
.pill { display: inline-flex; align-items: center; gap: 6px; padding: 3px 10px; border-radius: 999px; background: var(--surface); border: 1px solid var(--border); font-size: 12.5px; color: var(--muted); }
.pill b { color: var(--text); font-weight: 600; }
.stats { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; margin-top: 20px; }
.stat { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 14px 16px; box-shadow: var(--shadow); }
.stat .v { font-size: 22px; font-weight: 700; letter-spacing: -.02em; line-height: 1.2; }
.stat .k { font-size: 12px; color: var(--muted); text-transform: uppercase; letter-spacing: .06em; font-weight: 600; }
.stat.add .v { color: var(--add); } .stat.del .v { color: var(--del); }
.meter { display: inline-flex; gap: 3px; vertical-align: middle; margin-right: 8px; }
.meter i { width: 14px; height: 8px; border-radius: 2px; background: var(--border); }
.meter i.on { background: var(--accent); }
.meter.l4 i.on { background: var(--orange); } .meter.l5 i.on { background: var(--del); }

/* panels */
.panel { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); box-shadow: var(--shadow); margin-bottom: 20px; overflow: hidden; }
.panel > .h { display: flex; align-items: center; gap: 10px; padding: 12px 18px; border-bottom: 1px solid var(--border-soft); background: var(--surface-2); }
.panel > .h h2 { font-size: 15px; font-weight: 650; margin: 0; letter-spacing: -.005em; }
.panel > .h .aside { margin-left: auto; font-size: 12.5px; color: var(--muted); }
.panel > .b { padding: 16px 18px; }
.panel > .b.flush { padding: 0; }
.tldr { font-size: 16px; padding-bottom: 14px; margin-bottom: 14px; border-bottom: 1px dashed var(--border); }

/* labels */
.label, .sev, .st { display: inline-flex; align-items: center; gap: 5px; font-size: 11.5px; font-weight: 600; padding: 2px 9px; border-radius: 999px; white-space: nowrap; border: 1px solid transparent; }
.label::before, .sev::before, .st::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: currentColor; }
.label.feat { color: var(--add); background: var(--add-bg); }
.label.fix, .label.breaking, .label.security { color: var(--del); background: var(--del-bg); }
.label.refactor { color: var(--purple); background: var(--purple-bg); }
.label.perf { color: var(--orange); background: var(--orange-bg); }
.label.docs { color: var(--accent); background: var(--accent-soft); }
.label.test { color: var(--teal); background: var(--teal-bg); }
.label.chore { color: var(--muted); background: var(--surface-2); border-color: var(--border); }
.sev.critical { color: var(--del); background: var(--del-bg); } .sev.major { color: var(--orange); background: var(--orange-bg); }
.sev.minor { color: var(--chg); background: var(--chg-bg); } .sev.nitpick { color: var(--muted); background: var(--surface-2); border-color: var(--border); }
.sev.info { color: var(--accent); background: var(--accent-soft); }
.st.pass { color: var(--add); background: var(--add-bg); } .st.warn { color: var(--chg); background: var(--chg-bg); } .st.fail { color: var(--del); background: var(--del-bg); }

/* summary */
.sum-group { display: grid; grid-template-columns: 150px minmax(0, 1fr); gap: 12px; padding: 10px 0; border-top: 1px solid var(--border-soft); }
.sum-group:first-of-type { border-top: 0; padding-top: 0; }
.sum-group .label { justify-self: start; margin-top: 2px; }

/* tables */
table { width: 100%; border-collapse: collapse; font-size: 14px; }
th, td { text-align: left; padding: 11px 18px; border-bottom: 1px solid var(--border-soft); vertical-align: top; }
th { font-size: 11.5px; text-transform: uppercase; letter-spacing: .06em; color: var(--muted); font-weight: 600; background: var(--surface-2); }
tr:last-child td { border-bottom: 0; }
tbody tr:hover td { background: color-mix(in srgb, var(--surface-2) 60%, transparent); }
.table-wrap { overflow-x: auto; }
table.changes td:first-child { width: 42%; }
.cohort-title { font-weight: 600; display: block; margin-bottom: 6px; }
.chips { display: flex; flex-wrap: wrap; gap: 4px; margin-top: 6px; }
.chip { font-family: var(--mono); font-size: 11.5px; padding: 1px 7px; border-radius: 6px; background: var(--surface-2); color: var(--muted); border: 1px solid var(--border-soft); overflow-wrap: anywhere; }

/* compare */
.compare { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); }
.compare > div { padding: 16px 18px; }
.compare > div + div { border-left: 1px solid var(--border-soft); }
.compare h3 { font-size: 11.5px; text-transform: uppercase; letter-spacing: .08em; margin: 0 0 8px; }
.compare .before h3 { color: var(--del); } .compare .after h3 { color: var(--add); }

/* diagram */
.diagram { overflow-x: auto; }
.diagram pre.mermaid { background: none; border: 0; margin: 0; display: flex; justify-content: center; }
.legend { display: flex; gap: 16px; font-size: 12.5px; color: var(--muted); margin-top: 12px; flex-wrap: wrap; }
.legend span::before { content: ""; display: inline-block; width: 10px; height: 10px; border-radius: 3px; margin-right: 6px; vertical-align: -1px; }
.legend .l-add::before { background: var(--add); } .legend .l-chg::before { background: var(--chg); } .legend .l-del::before { background: var(--del); }

/* collapsibles */
details.fold { border-top: 1px solid var(--border-soft); }
details.fold:first-child { border-top: 0; }
details.fold > summary { list-style: none; cursor: pointer; display: flex; align-items: center; gap: 10px; padding: 12px 18px; }
details.fold > summary::-webkit-details-marker { display: none; }
details.fold > summary::before { content: ""; width: 7px; height: 7px; border-right: 2px solid var(--muted); border-bottom: 2px solid var(--muted); transform: rotate(-45deg); transition: transform .15s; flex: none; }
details.fold[open] > summary::before { transform: rotate(45deg); }
details.fold > summary:hover { background: var(--surface-2); }
details.fold > summary .t { font-weight: 600; }
details.fold > summary .loc { font-family: var(--mono); font-size: 12px; color: var(--muted); margin-left: auto; overflow-wrap: anywhere; text-align: right; }
details.fold > summary .num { font-family: var(--mono); font-size: 12px; color: var(--accent); }
details.fold > .fb { padding: 0 18px 16px 35px; }

/* code */
figure.snippet { margin: 14px 0; }
figure.snippet figcaption { font-family: var(--mono); font-size: 12px; color: var(--muted); padding: 6px 12px; background: var(--surface-2); border: 1px solid var(--border); border-bottom: 0; border-radius: 8px 8px 0 0; }
pre { background: var(--code-bg); border: 1px solid var(--border); border-radius: 8px; padding: 12px 14px; overflow-x: auto; line-height: 1.55; margin: 0; }
figure.snippet pre { border-radius: 0 0 8px 8px; }
figure.suggestion figcaption { color: var(--accent); }
.split { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 12px; align-items: start; }
.split figure { margin: 0; min-width: 0; }
.split .before figcaption { box-shadow: inset 3px 0 var(--del); } .split .after figcaption { box-shadow: inset 3px 0 var(--add); }
pre.diff { padding: 8px 0; }
pre.diff .ln { display: block; min-width: max-content; padding: 0 14px; white-space: pre; min-height: 1.55em; }
pre.diff .ln.add { background: var(--add-bg); color: var(--add); } pre.diff .ln.del { background: var(--del-bg); color: var(--del); }
pre.diff .ln.hunk { color: var(--accent); background: var(--accent-soft); } pre.diff .ln.ctx { color: var(--muted); }
ol.notes { margin: 12px 0 0; padding-left: 22px; font-size: 14px; } ol.notes li { margin-bottom: 5px; }

/* cards */
.grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 12px; }
.card { border: 1px solid var(--border-soft); border-radius: 10px; padding: 14px 16px; background: var(--surface); }
.card h3 { font-size: 14.5px; margin: 0 0 6px; }
.card p { font-size: 14px; }
.card .why { font-size: 13px; color: var(--muted); border-top: 1px dashed var(--border); padding-top: 8px; margin-top: 8px; }

/* files */
details.dir > summary { list-style: none; cursor: pointer; padding: 10px 18px; font-family: var(--mono); font-size: 12.5px; font-weight: 600; border-top: 1px solid var(--border-soft); display: flex; gap: 8px; }
details.dir:first-child > summary { border-top: 0; }
details.dir > summary::-webkit-details-marker { display: none; }
details.dir > summary::before { content: "+"; color: var(--muted); width: 10px; } details.dir[open] > summary::before { content: "\2212"; }
.file { display: grid; grid-template-columns: 24px minmax(0, 1.3fr) 110px minmax(0, 2fr); gap: 12px; align-items: center; padding: 7px 18px 7px 36px; border-top: 1px solid var(--border-soft); font-size: 13.5px; }
.file .path { font-family: var(--mono); font-size: 12px; overflow-wrap: anywhere; }
.file .role { color: var(--muted); }
.status { font-family: var(--mono); font-size: 10.5px; font-weight: 700; text-align: center; border-radius: 4px; padding: 1px 0; }
.status.A { color: var(--add); background: var(--add-bg); } .status.D { color: var(--del); background: var(--del-bg); }
.status.M { color: var(--chg); background: var(--chg-bg); } .status.R { color: var(--accent); background: var(--accent-soft); }
.bar { display: flex; height: 6px; border-radius: 3px; overflow: hidden; background: var(--surface-2); }
.bar .a { background: var(--add); } .bar .d { background: var(--del); }
.bar-n { font-family: var(--mono); font-size: 11px; color: var(--muted); }

.checks td:first-child { width: 90px; } .checks td:nth-child(2) { font-weight: 600; width: 200px; }
.commits { list-style: none; padding: 0; margin: 0; font-size: 14px; }
.commits li { padding: 9px 18px; border-top: 1px solid var(--border-soft); margin: 0; } .commits li:first-child { border-top: 0; } .commits code { margin-right: 8px; }
footer { color: var(--muted); font-size: 12.5px; text-align: center; padding-top: 12px; }
.hljs-keyword, .hljs-selector-tag, .hljs-built_in { color: var(--k); }
.hljs-string, .hljs-regexp, .hljs-addition { color: var(--s); }
.hljs-comment, .hljs-quote { color: var(--c); font-style: italic; }
.hljs-number, .hljs-literal, .hljs-symbol { color: var(--n); }
.hljs-title, .hljs-title.function_, .hljs-section { color: var(--f); }
.hljs-type, .hljs-title.class_, .hljs-attr, .hljs-attribute, .hljs-meta, .hljs-name { color: var(--t); }
.hljs-deletion { color: var(--del); }
@media (max-width: 820px) {
  .topbar .in { padding: 8px 14px; gap: 10px; } .brand span { display: none; }
  .wrap { padding: 22px 14px 64px; }
  .stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .sum-group { grid-template-columns: 1fr; gap: 6px; }
  .compare, .split { grid-template-columns: 1fr; } .compare > div + div { border-left: 0; border-top: 1px solid var(--border-soft); }
  table.changes td:first-child { width: auto; }
  details.fold > summary { flex-wrap: wrap; } details.fold > summary .loc { margin-left: 17px; text-align: left; width: 100%; }
  details.fold > .fb { padding-left: 18px; }
  .file { grid-template-columns: 24px minmax(0, 1fr) 80px; padding-left: 18px; } .file .role { grid-column: 2 / -1; }
}
</style>
</head>
<body>
<header class="topbar"><div class="in">
  <div class="brand">digest<span class="muted" style="font-weight:500">· <!-- repo-name --></span></div>
  <nav>
    <!-- one link per section you keep -->
    <a href="#summary">Summary</a>
    <a href="#walkthrough">Walkthrough</a>
    <a href="#changes">Changes</a>
    <a href="#diagram">Diagram</a>
    <a href="#effort">Effort</a>
    <a href="#review">Review notes</a>
    <a href="#checks">Checks</a>
    <a href="#deep-dive">Deep dive</a>
    <a href="#files">Files</a>
  </nav>
  <button type="button" class="btn" id="fold">Expand all</button>
  <button type="button" class="btn" id="theme">Theme</button>
</div></header>
<main class="wrap">

<section class="hero" id="top">
  <div class="eyebrow"><!-- Commit / Range / Branch / PR / Work-in-progress digest --></div>
  <h1><!-- plain-language headline --></h1>
  <div class="subject"><!-- raw commit subject (or range / PR title) --></div>
  <div class="meta">
    <span class="label feat"><!-- feat --></span>
    <span class="pill"><b><!-- a1b2c3d --></b></span>
    <span class="pill"><!-- author --></span>
    <span class="pill"><!-- 2026-01-31 --></span>
    <span class="pill"><!-- branch / tag --></span>
  </div>
  <div class="stats">
    <div class="stat"><div class="v"><!-- 7 --></div><div class="k">Files</div></div>
    <div class="stat add"><div class="v">+<!-- 120 --></div><div class="k">Additions</div></div>
    <div class="stat del"><div class="v">−<!-- 34 --></div><div class="k">Deletions</div></div>
    <div class="stat"><div class="v"><span class="meter"><i class="on"></i><i class="on"></i><i class="on"></i><i></i><i></i></span><!-- 3 --></div><div class="k">Review effort · <!-- Moderate --></div></div>
  </div>
</section>

<section class="panel" id="summary">
  <div class="h"><h2>Summary</h2></div>
  <div class="b">
    <p class="tldr"><!-- one-sentence plain-language TL;DR --></p>
    <!-- one .sum-group per non-empty category -->
    <div class="sum-group">
      <span class="label feat">New Features</span>
      <ul><li><!-- release-note bullet --></li></ul>
    </div>
  </div>
</section>

<section class="panel" id="walkthrough">
  <div class="h"><h2>Walkthrough</h2></div>
  <div class="b"><p><!-- problem, approach, what behaves differently --></p></div>
</section>

<section class="panel" id="changes">
  <div class="h"><h2>Changes</h2><span class="aside"><!-- 5 cohorts · 7 files --></span></div>
  <div class="b flush table-wrap"><table class="changes">
    <thead><tr><th>Cohort / Files</th><th>Summary</th></tr></thead>
    <tbody>
      <tr>
        <td><a class="cohort-title" href="#change-1"><!-- theme title --></a><span class="label refactor"><!-- Refactor --></span>
          <div class="chips"><span class="chip"><!-- path/to/file.ts --></span></div></td>
        <td><!-- 2–3 sentences --></td>
      </tr>
    </tbody>
  </table></div>
</section>

<section class="panel" id="diagram">
  <div class="h"><h2><!-- Sequence diagram / Component diagram --></h2></div>
  <div class="b diagram">
<pre class="mermaid">
sequenceDiagram
  %% or: flowchart TD with these classDefs and :::added / :::changed / :::removed nodes
  %% classDef added fill:#dafbe1,stroke:#1a7f37,color:#0f3d1f
  %% classDef changed fill:#fff8c5,stroke:#9a6700,color:#4d3800
  %% classDef removed fill:#ffebe9,stroke:#cf222e,color:#6e1016,stroke-dasharray:4 3
</pre>
    <!-- legend only for flowcharts: <div class="legend"><span class="l-add">new</span><span class="l-chg">changed</span><span class="l-del">removed</span></div> -->
    <p class="muted" style="margin-top:12px"><!-- one-sentence caption --></p>
  </div>
</section>

<section class="panel" id="before-after">
  <div class="h"><h2>Before → After</h2></div>
  <div class="compare">
    <div class="before"><h3>Before</h3><ul><li><!-- --></li></ul></div>
    <div class="after"><h3>After</h3><ul><li><!-- --></li></ul></div>
  </div>
</section>

<section class="panel" id="effort">
  <div class="h"><h2>Estimated review effort</h2></div>
  <div class="b"><p><span class="meter"><i class="on"></i><i class="on"></i><i class="on"></i><i></i><i></i></span><b><!-- 3 · Moderate --></b> <span class="muted">· ~<!-- 30 --> min</span></p>
  <p class="muted"><!-- one-line reason --></p></div>
</section>

<section class="panel" id="review">
  <div class="h"><h2>Review notes</h2><span class="aside"><!-- 1 major · 2 minor --></span></div>
  <div class="b flush">
    <details class="fold" open>
      <summary><span class="sev major">major</span><span class="t"><!-- finding title --></span><span class="loc"><!-- path/to/file.ts:42 --></span></summary>
      <div class="fb">
        <p><!-- 1–3 sentences: what, why it matters; "possibly" if unverified --></p>
        <figure class="snippet suggestion">
          <figcaption>Suggestion · <!-- path/to/file.ts --></figcaption>
<pre class="diff">-old line
+suggested line</pre>
        </figure>
      </div>
    </details>
  </div>
</section>

<section class="panel" id="checks">
  <div class="h"><h2>Checks</h2></div>
  <div class="b flush table-wrap"><table class="checks">
    <thead><tr><th>Status</th><th>Check</th><th>Evidence</th></tr></thead>
    <tbody>
      <tr><td><span class="st pass">pass</span></td><td>Tests</td><td><!-- one line --></td></tr>
      <tr><td><span class="st warn">warn</span></td><td>Docs</td><td><!-- --></td></tr>
    </tbody>
  </table></div>
</section>

<section class="panel" id="deep-dive">
  <div class="h"><h2>Deep dive</h2><span class="aside">annotated code per cohort</span></div>
  <div class="b flush">
    <details class="fold" id="change-1" open>
      <summary><span class="num">01</span><span class="t"><!-- theme title --></span><span class="label refactor"><!-- Refactor --></span><span class="loc"><!-- 3 files · +80 −12 --></span></summary>
      <div class="fb">
        <div class="chips" style="margin-bottom:10px"><span class="chip"><!-- path/to/file.ts --></span></div>
        <p><!-- what changed and why --></p>

        <figure class="snippet">
          <figcaption><!-- path/to/file.ts · L12–40 · new --></figcaption>
          <pre><code class="language-typescript"><!-- escaped code --></code></pre>
        </figure>

        <figure class="snippet">
          <figcaption><!-- path/to/file.ts · diff --></figcaption>
<pre class="diff">@@ -10,4 +10,6 @@
 context line
-removed line
+added line</pre>
        </figure>

        <div class="split">
          <figure class="snippet before"><figcaption>Before · <!-- path --></figcaption><pre><code class="language-typescript"><!-- --></code></pre></figure>
          <figure class="snippet after"><figcaption>After · <!-- path --></figcaption><pre><code class="language-typescript"><!-- --></code></pre></figure>
        </div>

        <ol class="notes"><li><!-- note on an important line --></li></ol>
      </div>
    </details>
  </div>
</section>

<section class="panel" id="concepts">
  <div class="h"><h2>Key concepts</h2></div>
  <div class="b"><div class="grid">
    <div class="card" id="concept-<!-- id -->">
      <h3><!-- concept --></h3>
      <p><!-- what it is --></p>
      <div class="why"><!-- why it matters in this change --></div>
    </div>
  </div></div>
</section>

<section class="panel" id="new">
  <div class="h"><h2>New implementations</h2></div>
  <div class="b flush table-wrap"><table>
    <thead><tr><th>Symbol</th><th>Kind</th><th>Where</th><th>Purpose</th></tr></thead>
    <tbody>
      <tr><td><code><!-- name(sig) --></code></td><td><!-- function --></td><td><code><!-- file --></code></td><td><!-- purpose --></td></tr>
    </tbody>
  </table></div>
</section>

<section class="panel" id="files">
  <div class="h"><h2>Files</h2><span class="aside"><!-- 7 files · +120 −34 --></span></div>
  <div class="b flush">
    <details class="dir" open>
      <summary><!-- src/ (3 files) --></summary>
      <!-- width % = lines / largest file's total lines * 100 -->
      <div class="file">
        <span class="status A">A</span>
        <span class="path"><!-- src/file.ts --></span>
        <span><div class="bar"><span class="a" style="width:60%"></span><span class="d" style="width:10%"></span></div><span class="bar-n">+60 −10</span></span>
        <span class="role"><!-- one-line role --></span>
      </div>
    </details>
  </div>
</section>

<section class="panel" id="commits">
  <div class="h"><h2>Commits</h2></div>
  <ul class="commits"><li><code><!-- a1b2c3d --></code><!-- subject --></li></ul>
</section>

<footer>Generated by <code>digest</code> · <!-- target, e.g. a1b2c3d or main..feature --> · <!-- generation date --></footer>
</main>
<script>
(function () {
  var root = document.documentElement, KEY = 'digest-theme';
  try { var saved = localStorage.getItem(KEY); if (saved) root.dataset.theme = saved; } catch (e) {}
  var isDark = function () { return root.dataset.theme ? root.dataset.theme === 'dark' : matchMedia('(prefers-color-scheme: dark)').matches; };
  var diagrams = Array.prototype.map.call(document.querySelectorAll('pre.mermaid'), function (el) { return { el: el, src: el.textContent }; });
  var renderDiagrams = function () {
    if (!window.mermaid || !diagrams.length) return;
    diagrams.forEach(function (d) { d.el.removeAttribute('data-processed'); d.el.textContent = d.src; });
    mermaid.initialize({ startOnLoad: false, theme: isDark() ? 'dark' : 'neutral', securityLevel: 'strict', fontFamily: 'ui-sans-serif, system-ui, sans-serif' });
    mermaid.run({ nodes: diagrams.map(function (d) { return d.el; }) }).catch(function () {});
  };
  document.getElementById('theme').addEventListener('click', function () {
    root.dataset.theme = isDark() ? 'light' : 'dark';
    try { localStorage.setItem(KEY, root.dataset.theme); } catch (e) {}
    renderDiagrams();
  });
  var esc = function (s) { return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;'); };
  document.querySelectorAll('pre.diff').forEach(function (pre) {
    pre.innerHTML = pre.textContent.replace(/\n$/, '').split('\n').map(function (l) {
      var c = l.startsWith('@@') ? 'hunk' : l[0] === '+' ? 'add' : l[0] === '-' ? 'del' : 'ctx';
      return '<span class="ln ' + c + '">' + esc(l) + '</span>';
    }).join('');
  });
  if (window.hljs) hljs.highlightAll();
  renderDiagrams();
  var folds = Array.prototype.slice.call(document.querySelectorAll('details'));
  var foldBtn = document.getElementById('fold');
  foldBtn.addEventListener('click', function () {
    var open = folds.some(function (d) { return !d.open; });
    folds.forEach(function (d) { d.open = open; });
    foldBtn.textContent = open ? 'Collapse all' : 'Expand all';
  });
  document.querySelectorAll('a[href^="#change-"]').forEach(function (a) {
    a.addEventListener('click', function () { var d = document.querySelector(a.getAttribute('href')); if (d) d.open = true; });
  });
  var links = Array.prototype.slice.call(document.querySelectorAll('.topbar nav a'));
  var obs = new IntersectionObserver(function (entries) {
    entries.forEach(function (e) {
      if (!e.isIntersecting) return;
      links.forEach(function (a) { a.classList.toggle('active', a.getAttribute('href') === '#' + e.target.id); });
    });
  }, { rootMargin: '-20% 0px -70% 0px' });
  document.querySelectorAll('main > section[id]').forEach(function (s) { obs.observe(s); });
})();
</script>
</body>
</html>
```

The highlight.js and Mermaid scripts load from a CDN; offline, the page still reads fine (plain code, diagram source as text).

### 6. Save and open

**Location** — unless `--out` was given, write to `<repo root>/.digests/<name>.html`, where `<name>` is:
- single commit: `<short-sha>-<slug>` (slug = 3–6 hyphenated words from the headline)
- range / branch / PR: `<from>..<to>-<slug>`, `branch-<branch>-<slug>`, `pr-<n>-<slug>` (replace `/` with `-`)
- `--wip`: `wip-<YYYYMMDD-HHMM>-<slug>`

Keep `.digests/` out of git without touching tracked files: if `.digests/` isn't already ignored (`git check-ignore -q .digests/x`), append `.digests/` to the repo's local exclude file (`git rev-parse --git-path info/exclude`).

**Sanity-check** before reporting:
- Every template comment is gone — filled slots and guidance comments alike (`grep -c '<!--' <file>` prints `0`).
- Every `<pre class="mermaid">` block has valid syntax (labels with punctuation quoted, no unescaped `<`/`>`).
- Every top-bar nav link points at a section that exists, and every `#change-N` link in the Changes table has a matching deep-dive panel.

**Open** it, unless `--no-open` was given: `xdg-open <file>` on Linux, `open <file>` on macOS, `start "" <file>` on Windows. Run it detached and ignore its output; if no opener exists, just print the path.

### 7. Report

Print:
- The absolute path of the HTML file (as a `file://` URL too)
- The headline and the TL;DR
- Review effort (score + label) and the review notes' severity counts, listing any `critical`/`major` titles
- A one-line outline of the change cohorts
- Anything you had to infer rather than read (e.g. "intent inferred — no PR or commit body")
