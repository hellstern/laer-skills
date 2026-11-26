# Mappen og SKILL.md

En skill er en mappe. Kun én fil er påkrævet: `SKILL.md`. Resten bruger du, når skill'en vokser.

```text
ledelsesnotat/
  SKILL.md           påkrævet: navn, description og instruktioner
  eksempel.md        valgfri: et godt notat at efterligne
  tjekliste.md       valgfri: tjek før aflevering
```

En større skill bruger tre faste undermapper:

```text
min-skill/
  SKILL.md
  references/        viden, der læses, når der er brug for den
  scripts/           kode, som Claude kører
  assets/            skabeloner og filer, der bruges i resultatet
```

## SKILL.md i to dele

`SKILL.md` består af to dele: **indstillinger** øverst mellem to linjer med `---`, og **instruktioner** under.

```markdown
---
name: ledelsesnotat
description: Brug denne skill, når jeg beder om et ledelsesnotat, et beslutningsoplæg eller en kort status til en direktion ud fra data eller mine noter. Skriver højst én side i fire faste afsnit.
---

# Ledelsesnotat

Du skriver for en travl direktør, der skal kunne træffe en beslutning efter to minutters læsning.

## Notatets opbygning
1. Hvad vi ved
2. Hvad vi ikke ved
3. Hvad vi anbefaler
4. Hvad vi måler næste gang

## Til sidst
Gennemgå notatet med `tjekliste.md`.
```

Delen mellem `---` kaldes **frontmatter**. Den skal stå allerførst i filen, uden tomme linjer over.

| Felt | Regler | Betydning |
| --- | --- | --- |
| `name` | Små bogstaver, tal og bindestreg. Højst 64 tegn. Samme navn som mappen | Skill'ens navn. Må ikke indeholde ordene "claude" eller "anthropic" |
| `description` | Hvad skill'en gør, og hvornår den skal bruges. Hold den kort, se [Skriv en god description](../byg/description.md) | Det, Claude bruger til at vælge skill'en |

Der findes flere felter, men de varierer fra værktøj til værktøj. Se [Felter i SKILL.md](../opslag/felter.md). Til kurset har du kun brug for de to.

## Fem fejl, der ofte går igen

| Fejl | Hvad der sker | Ret det sådan |
| --- | --- | --- |
| Filen hedder `skill.md` eller `SKILL.md.txt` | Skill'en bliver ikke fundet, eller uploaden fejler | Filen skal hedde præcis `SKILL.md`. Slå filendelser til i Stifinder eller Finder |
| Mappen hedder noget andet end `name` | Uploaden kan fejle, og OpenCode bruger mappens navn | Giv mappen og `name` samme navn |
| Store bogstaver eller mellemrum i `name` | Navnet bliver afvist | `ledelsesnotat`, ikke `Ledelses Notat` |
| Tom linje eller tekst over den første `---` | Indstillingerne bliver ikke læst | Frontmatter skal starte på første linje |
| ZIP-filen indeholder løse filer i stedet for mappen | Uploaden fejler | Pak **mappen**, ikke filerne i den. Se [Upload og test i Claude](../byg/upload-claude.md) |

!!! info "Hvad er YAML og Markdown?"
    Frontmatter er skrevet i **YAML**: én indstilling pr. linje, med navn, kolon og værdi. Resten af filen er **Markdown**: almindelig tekst med `#` til overskrifter og `-` til punkter. Du kan skrive begge dele i Notesblok, TextEdit eller VS Code.

!!! example "Øvelse: find fejlene"
    Denne skill virker ikke. Find fire fejl.

    ```markdown

    ---
    name: Ugentlig Status
    description: Status.
    ---
    Skriv ugens status med overskrifterne Fremdrift, Risici og Næste uge.
    ```

    Mappen hedder `status-skill`, og filen hedder `Skill.md`.

??? success "Facit"
    1. Der er en tom linje over den første `---`.
    2. `name` har store bogstaver og mellemrum. Skriv `ugentlig-status`.
    3. Mappen hedder noget andet end `name`. Kald den `ugentlig-status`.
    4. Filen skal hedde `SKILL.md` med store bogstaver.

    Desuden er description for kort. "Status." siger ikke, hvad skill'en laver, eller hvornår den skal bruges. Det er ikke en teknisk fejl, men skill'en bliver næppe brugt.

!!! example "Tjekliste"
    - [ ] Jeg ved, at kun `SKILL.md` er påkrævet
    - [ ] Jeg kan forklare frontmatter og instruktioner
    - [ ] Jeg kender reglerne for `name`
    - [ ] Jeg kan finde de typiske fejl i en skill
