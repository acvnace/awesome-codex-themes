# Contributing

Thanks for helping make Awesome Codex Themes useful. This is a curated list, not a directory of every repository containing the words “Codex” and “theme.”

## Before You Submit

An entry should:

- Target the Codex App, Codex CLI, or a clearly identified Codex-related surface.
- Provide a working theme, skin, gallery, builder, manager, or substantial guide.
- Have a public URL and a useful README or documentation page.
- Explain how to preview, import, install, apply, and restore the project where relevant.
- Include real output, a reproducible preview, or inspectable theme files rather than concept art alone.
- State supported operating systems and important limitations.
- Be meaningfully different from projects already listed.
- Have seen a release, meaningful update, or maintainer response within the last twelve months.

Open-source tools should include a license. Projects without one may be accepted only when they are uniquely important to the ecosystem and the missing license is clear to users.

Do not submit:

- Bare repositories with no documentation.
- Generic editor themes with no Codex-compatible artifact or instructions.
- Copied or lightly renamed themes that do not credit their source palette.
- Projects that require disabling platform security globally.
- Closed-source downloads with no inspectable theme data, safety explanation, or rollback path.
- Affiliate links, referral codes, or promotional landing pages with no substantial free resource.
- Your project to multiple sections; choose the single best fit.

## Add an Entry

1. Add the item to the most specific section in `README.md`.
2. Keep entries alphabetized within their subsection.
3. Use the project’s canonical name and URL.
4. Write one objective sentence explaining why the project is useful.
5. Start the description with a capital letter and end it with a period.
6. Do not add star counts, release versions, “new,” or other values that become stale quickly.
7. Run the checks below.

Use this format:

```markdown
- [Project Name](https://example.com/) - Concise description of what makes it useful.
```

In the pull request description, include:

- The target surface: App, CLI, Skin, or Related.
- The supported platforms.
- A link to the import file, release, or installation instructions.
- A link to a preview or screenshot.
- A short explanation of what differentiates it from existing entries.
- Any safety, signing, compatibility, or restore caveats users should know.

## Local Checks

```bash
npx --yes awesome-lint
npx --yes lychee README.md CONTRIBUTING.md
```

Some sites rate-limit automated link checkers. A transient link-check failure is not a reason to remove a healthy project, but please confirm the URL manually and explain the exception in your pull request.

## Updating or Removing an Entry

Corrections, ownership changes, archived projects, broken imports, unsafe install behavior, and abandoned links are all valid reasons to open an issue or pull request. When removing an item, include evidence and prefer moving historically important work to the Historical subsection when it still teaches something useful.
