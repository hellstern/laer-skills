# Samme skill i OpenCode

I uge 6 arbejdede du med OpenCode. OpenCode læser skills direkte fra en mappe på din computer. Der er ingen ZIP-fil og ingen upload. Du lægger bare mappen det rigtige sted.

Har du ikke OpenCode, så spring siden over, eller installér det med [OpenCode-kurset](https://hellstern.github.io/laer-opencode/start/installer/).

## Trin 1: Lav et projekt

1. Lav en ny mappe, f.eks. `Dokumenter/skills-test`.
2. Kopiér `testinput-mindstrup-kommune.txt` ind i mappen.
3. Lav undermapperne `.opencode/skills` i projektet, og kopiér din mappe `ledelsesnotat` derind.

```text
skills-test/
  testinput-mindstrup-kommune.txt
  .opencode/
    skills/
      ledelsesnotat/
        SKILL.md
        eksempel.md
        tjekliste.md
```

!!! info "Skjulte mapper"
    Mapper, der begynder med punktum, er skjulte. På Mac viser du dem med Cmd+Shift+punktum i Finder. På Windows slår du **Skjulte elementer** til under **Vis** i Stifinder. Du kan også bede OpenCode om at lave mapperne og kopiere filerne for dig.

## Trin 2: Åbn projektet, og test

1. Åbn mappen `skills-test` som projekt i OpenCode.
2. Vælg en gratis model, f.eks. DeepSeek V4.1 Flash Free.
3. Start en **ny samtale**, og skriv:

```text
Skriv et ledelsesnotat til kommunaldirektør Birgitte Lauesen ud fra testinput-mindstrup-kommune.txt. Hun skal beslutte, om forsøget med AI-referater skal udvides til hele forvaltningen. Gem notatet som notat-mindstrup.md.
```

Agenten bør selv hente skill'en. Du kan se det, når den kalder værktøjet `skill`. Vil du være sikker, så peg direkte på den med `@ledelsesnotat` i opgaven.

4. Godkend, at agenten opretter `notat-mindstrup.md`, og tjek notatet mod facit på [Upload og test i Claude](upload-claude.md#trin-5-kontroller-resultatet).

## Sådan finder OpenCode dine skills

| Mappe | Gælder for |
| --- | --- |
| `.opencode/skills/<navn>/SKILL.md` | Dette projekt |
| `.claude/skills/<navn>/SKILL.md` eller `.agents/skills/<navn>/SKILL.md` | Dette projekt. Samme mappe virker også i Claude Code |
| `~/.config/opencode/skills/<navn>/SKILL.md` | Alle dine projekter. På Windows er `~` din brugermappe, f.eks. `C:\Users\dit-navn` |

Tre ting er anderledes end i Claude-appen:

- **Mappens navn er skill'ens id.** OpenCode bruger navnet på mappen, ikke `name` i frontmatter. Giv dem samme navn, så er der ingen tvivl.
- **Uden description er skill'en usynlig.** Agenten kan kun se skills, der har en description.
- **Ekstra filer læses ikke af sig selv.** Ligesom i Claude skal SKILL.md sige, hvornår `eksempel.md` og `tjekliste.md` skal læses.

!!! tip "Bestem, om agenten må bruge en skill"
    I `opencode.json` kan du sætte en regel for skills: `allow` (brug uden at spørge), `ask` (spørg først) eller `deny` (skjul og bloker). Se [OpenCodes dokumentation om skills](https://opencode.ai/docs/skills/).

!!! warning "Dine data og de gratis modeller"
    Alt, hvad agenten læser, sendes til modellen, også indholdet af dine skills. Brug kun opdigtede data, og læg aldrig hemmeligheder i en skill. Se [Modeller og dine data](https://hellstern.github.io/laer-opencode/start/modeller-og-data/) i OpenCode-kurset.

!!! example "Øvelse: sammenlign"
    Kør den samme opgave i Claude-appen og i OpenCode. Gem begge notater, og sammenlign dem med tjeklisten. Hvor er de ens, og hvor er de forskellige? Forskellen skyldes ikke skill'en, men modellen. Det er en vigtig pointe, når du senere tester: test med den model, skill'en skal bruges med.

!!! example "Tjekliste"
    - [ ] Jeg har lagt `ledelsesnotat` i `.opencode/skills` i et projekt
    - [ ] Agenten har brugt skill'en, enten af sig selv eller med `@ledelsesnotat`
    - [ ] Jeg ved, at mappens navn er skill'ens id i OpenCode
    - [ ] Jeg har sammenlignet resultatet med Claude-appen
