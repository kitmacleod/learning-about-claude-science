# Learning about Claude Science

Read it online: https://kitmacleod.github.io/learning-about-claude-science/

## First study: Claude and Claude Science compared on three water and climate tasks

A small, unblinded comparison run on 26 December 2026 with Claude Opus 5.6.

- `index.qmd`: the home page, with the main findings
- `user-needs.qmd`, `east-anglia.qmd`, `rainfall-datasets.qmd`: one page for each task, with both answers
- `method.qmd`: how the comparison was run, its limits and the reference checks
- `plain/`: answers written with ordinary web search, saved before any plugin instructions were opened (`FROZEN.txt` holds their checksums)
- `science/`: answers written with the Claude Science literature review method
- `prompts.qmd`: prompts and a scoring sheet for a fair rerun in separate chats
- `checks/`: result of the DOI check

To build it, install Quarto and run `quarto render`. The site is written to `docs/`, which GitHub Pages serves. `front-page.html` sends visitors there.

The answers are AI-generated and need expert checking before use.

## Licence

- **Text, tables and prompts:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`. You can share and adapt them, including commercially, if you give credit, link to the licence and say what you changed.
- **Code and configuration**, including `_quarto.yml` and any code added later: MIT. See `LICENSE-CODE`.

Suggested credit: Kit Macleod (2026), *Learning about Claude Science*, https://github.com/kitmacleod/learning-about-claude-science

The papers and datasets cited here keep their own licences.
