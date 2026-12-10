# AGENTS.md

Guidance for AI coding agents and humans working in this repository. `CLAUDE.md` is a symlink to this file. Keep
this file tool-agnostic and edit only this file.

Stephen Evans's CV as a single Markdown file, `README.md`, which GitHub renders on the repository page. There is no
code, build, test or deployment. This repository is **public**.

## Rules

1. **Only change facts the owner gives you.** Never invent or embellish dates, employers, skills or achievements.
   Rewording for clarity is fine; changing what a line claims is not.
2. **Add no personal contact details** (phone, home address, personal email) unless the owner asks. The repo is
   public.

## Layout

- `README.md`: the whole CV. Sections, in order: Profile, Key Skills, Career History, Education, Additional
  Information.
- The link bar under the title jumps to those sections by GitHub's heading anchors (`#key-skills`,
  `#career-history`, ...). Renaming a `##` heading changes its anchor, so update the link bar to match.

## Conventions

- Career History is newest first. Each role is usually a bold line `**<Month Year> to <Month Year|Present> – <Title>,
  <Company>**` followed by one paragraph.
- Key Skills: a bold line per skill area with years, then a bullet list.
- Older text uses HTML entities (`&#39;`, `&quot;`, `&amp;`). They render correctly; plain characters are fine in new
  text. Don't convert the whole file as part of another change.
- UK English spelling.

## Readability

- Make code explain itself: choose function, variable and type names that say what a thing does and why it exists, so a reader understands the intent without a comment.
- When a block needs explaining, prefer renaming it or extracting a well-named function over adding a comment.
- Write a comment only for the "why" a name cannot carry: a workaround, a non-obvious constraint, or a link to a ticket or issue.
- Do not write comments that restate what the code does.

## Workflow

- Check the result in GitHub's rendered preview (or any Markdown preview) and click each link in the link bar.
- Open pull requests against `main` and assign them to `@sevansoft`.
