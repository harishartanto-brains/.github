# Commit message format

Every commit message consists of a mandatory **header** and an optional **body**.

```
<header>

<body>
```

Write a body when the diff alone cannot explain the change: non-obvious motivation, a recurring problem being prevented, rejected alternatives, or external constraints. Small, self-evident changes (a one-line rule, a model update, a rename) need the header only.

Rule of thumb: if a reader inspecting `git log` later would ask "why?", write the body.

## Header

```
<type>: <summary>
```

`<type>` must be one of:

| Type | For |
| --- | --- |
| **add** | a new skill, rule, workflow, or file |
| **fix** | a broken command, script, or incorrect instruction |
| **update** | an intentional workflow, policy, or agent/model configuration change |
| **refactor** | restructuring rules or skills without changing workflow behaviour |
| **docs** | documentation-only changes (e.g., `README.md`, `CONTRIBUTING.md`) |
| **chore** | maintenance that changes no behaviour (e.g., `.gitignore`, repo config, tooling) |
| **revert** | reverting an earlier commit when rewriting history is unsafe (see below) |

Choose the type by the commit's primary purpose, not by every file it touches; a mixed commit takes the type of its dominant change. In Brain repositories, `AGENTS.md`, `.agents/rules/**`, and `.agents/skills/**` define operational behaviour — edits to them use `add`, `fix`, `update`, or `refactor`, not `docs`.

### Summary

- imperative, present tense: `remove`, not `removed` or `removes`
- lowercase first letter; proper nouns and acronyms keep their canonical case (e.g., `GitHub`, `Linear`, `Linux`, `CLI`, `MCP`)
- no trailing period
- English
- omit unnecessary definite articles on newly introduced items (`add: plan review skill`, not `add: the plan review skill`)
- omit redundant file names when a single-file change is already obvious from the type or diff (`docs: tighten new-session opening prompt`, not `docs: tighten new-session opening prompt in README.md`)

Examples:
- `add: initial MCP tool configuration`
- `update: require Linear status check before review`
- `docs: note Linux environment requirement for skill scripts`

### Proper nouns, acronyms, and identifiers

- **Acronyms** stay uppercase (e.g., `API`, `CLI`, `MCP`, `PNG`, `POSIX`, `PR`, `SHA`, `SSH`, `URL`, `WSL`)
- **Proper nouns** (products, platforms, OS) keep canonical capitals (e.g., `GitHub`, `Linear`, `Linux`, `Python`)
- **Identifiers** (file names, directories, commands, flags) keep their exact spelling (e.g., `AGENTS.md`, `SKILL.md`, `workflow.md`, `gh`, `python3`)

## Body

Apply the same style rules as the summary (statement form rather than imperative), plus:

- lowercase the first letter of every sentence; a sentence opening with a proper noun, acronym, or identifier keeps that token's canonical case (`Linear MCP requires…`, `workflow.md defines…`)
- focus on why the change is made and its effect rather than restating the header or enumerating the diff; prior behaviour may use past tense
- keep the body concise; prefer one or two direct sentences over a single sprawling clause
- keep messages self-contained: omit session narrative (e.g., `as agreed`, `per review`, `during audit`), implicit references to adjacent commits, and external references that cannot be resolved from the repository alone (e.g., issue IDs, tracker links, undocumented external sections)

Example:

```
update: isolate Brain and Worker into separate projects

direct agent messaging is unavailable across separate project workspaces, so handoff uses explicit prompt templates and shared plan artifacts.
```

## Correcting a commit

Prefer rebuilding `main` history rather than adding follow-up fix commits whenever the commit is still local or near the tip of `main` and safe to rewrite:

- keep each commit's author, author date, and message unless its scope changes;
- if the commit was already pushed, push with `git push --force-with-lease=main:<full SHA of the previous main>`.

Use `revert:` only when history has progressed far enough that rewriting is no longer practical or safe: begin the header with `revert: <original header>` and include `This reverts commit <SHA>` plus the reason in the body.
