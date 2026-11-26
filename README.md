# Lær skills

Et dansk kursus i at bygge, teste og dele skills til Claude og OpenCode, skrevet til deltagere, der ikke er udviklere. Lavet af [Azanta](https://azanta.ai) til deltagerne på vores AI-forløb som repetition og opslag.

**Læs kurset her: https://hellstern.github.io/laer-skills/**

## Om repoet

Hjemmesiden er bygget med MkDocs Material, på samme måde som [Lær OpenCode](https://github.com/hellstern/laer-opencode). Hver gang der pushes til `main`, bygger en GitHub Action siden og lægger den på GitHub Pages.

- `mkdocs.yml`: menu og opsætning
- `docs/`: alle sider i Markdown
- `docs/stylesheets/azanta.css`: Azanta-farver
- `docs/filer/`: skills, testdata og testark til download

Se siden lokalt:

```
pip install mkdocs-material
mkdocs serve
```

## Kilder

Indholdet bygger på forløbets materiale fra uge 1 og 2 og på:

- https://code.claude.com/docs/en/skills
- https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
- https://opencode.ai/docs/skills/
- https://agentskills.io/skill-creation/evaluating-skills

Tjekket 27. november 2026.
