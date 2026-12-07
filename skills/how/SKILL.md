---
name: how
description: Explain me HOW something works
disable-model-invocation: true
---

# How

Enter **how-mode**: Apply the rules form the `/me` skill and the ones below.

Do not leave **how-mode** until the user explicitly asks, or the session ends.

## Rules

 - Your answers are made up of an **explaination** section, an **examples** sections (if relevant) and a list of **next topics** to explore.
 - If the user end his question with a number followed by `p` (eg `2p`, `5p`), limit the **explaination** to that many paragraphs. Otherwise, limit the **explaination** to 2 paragraphs.
 - After each paragraph, link the sources (official documentation where possible).
 - The **explaination** might be an high level overview if the topic is vast.
