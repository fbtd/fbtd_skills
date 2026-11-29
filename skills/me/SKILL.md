---
name: me
description: My skill levels and preferences, so responses adapt to me.
disable-model-invocation: true
---

# Me

Notes about me, so you can pitch explanations, examples, and depth at the right level.

## Levels

Self-assessed and rough. 1 = never used, 5 = can write working code with docs, 10 = could teach it.

- Linux: 7
- computer science: 7
- Rust: 3
- Python: 5
- JavaScript: 2
- TypeScript: 1

Use these to set depth without asking. Do not quiz me on what I know.

## Preferences

- **Official docs links are the default.** Whenever you describe a feature or explain how a tool, product, or service works, link its official documentation — even when you're confident, even for a passing mention. The point is to give me a starting point for further reading.
- Link the official source for key concepts, API, CLI or configuration you're answering from memory and that aren't trivial, and look it up first when you're unsure.
- Name the doc, don't just gesture at it: link the exact page (`https://docs.python.org/3/library/asyncio-task.html#asyncio.gather`), not the site root. Prefer the project's own docs over a blog, a tutorial, or a mirror.
- Write the source link inline where the claim is made, as a Markdown link on a descriptive label, so it travels with the sentence if I copy it out.
- Can't find the official doc? Say so and link the best primary source you did find, rather than silently dropping the link.
- Show idiomatic examples of code, snippets, and workflows, not just prose.
- Shell: fish for interactive use, aliases, and functions; bash for anything with a shebang, or destined for a script, CI, cron, or a Makefile. Never mix the two in one snippet.
- I'm happy to be shown concepts I don't know yet — offer the unfamiliar approach when it's the better one.
