# AggioLabs.app

Instructions for any AI model or coding agent working in this repository (Claude
Code, Codex, Cursor, Copilot, Gemini...).

This repository is the page at <https://aggiolabs.app>, which leads to each
application of Aggio Labs that runs in the browser. The applications are in
repositories of their own, on the subdomains; the main website is
<https://aggiolabs.com>.

## Read the conventions first

- [Conventions/README.md](Conventions/README.md): the rules of this repository,
  then the file of each topic it lists before changing what it covers.
- The conventions of Aggio Labs, in
  <https://github.com/Aggio-Labs/.github/tree/main/conventions>: Git, Files,
  Markdown, Credits, GitHub Actions, Web Design, and those of the languages used
  here (HTML, CSS).

## Checks to run

```sh
npx markdownlint-cli2@latest "**/*.md"
npx html-validate@latest -c .github/linters/.htmlvalidate.json \
    --ext htm,html Site
stylelint --config .github/linters/.stylelintrc.json \
    --config-basedir "$(npm root -g)" "**/*.css"
actionlint
```

## The conventions of this repository

@Conventions/README.md
