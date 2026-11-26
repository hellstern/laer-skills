# Fejlfinding

## Upload i Claude-appen

| Problem | Løsning |
| --- | --- |
| Jeg kan ikke se Skills under Customize | Slå **Code execution and file creation** til under Settings > Capabilities |
| Uploaden fejler | Tjek, at ZIP-filen indeholder mappen og ikke løse filer, og at filen hedder præcis `SKILL.md` |
| Fejl om frontmatter eller ukendte felter | Frontmatter skal starte på første linje. Brug kun `name`, `description` og de fælles felter. Se [Felter i SKILL.md](felter.md) |
| Fejl om navnet | `name` må kun have små bogstaver, tal og bindestreg, og ikke ordene "claude" eller "anthropic". Giv mappen samme navn |
| Fejl om description | Kort den ned. Hjælpesiden nævner højst 200 tegn |
| Jeg har to skills med samme navn | Slet den gamle under Customize > Skills, før du uploader den nye |

## Skill'en bliver ikke brugt

| Problem | Løsning |
| --- | --- |
| Claude bruger ikke min skill | Er den slået til? Står de ord, du skriver, i description? Test i en ny chat. Se [Bliver den brugt?](../test/triggertest.md) |
| Den bliver brugt nogle gange, men ikke altid | Description er tæt på grænsen. Tilføj flere af de ord, du bruger, og test igen |
| Den bliver brugt til opgaver, den ikke passer til | Gør description mere præcis. Skriv evt., hvad den ikke er til |
| Claude bruger en anden af mine skills i stedet | To descriptions overlapper. Gør dem tydeligt forskellige |
| Jeg kan ikke se, om den blev brugt | Spørg: "Hvilken skill brugte du, og hvilke filer i den læste du?" |

## Skill'en bliver brugt, men resultatet er forkert

| Problem | Løsning |
| --- | --- |
| Claude følger ikke en regel | Giv reglen en begrundelse, og vis et eksempel. Står den langt nede, så flyt den op |
| Eksempler eller tjekliste bliver ikke brugt | SKILL.md skal henvise til filen og sige hvornår. Tjek stavningen af filnavnet |
| Claude kopierer indholdet fra eksemplet | Skriv "Brug formen, ikke indholdet", og lad eksemplet handle om noget helt andet |
| Tallene er forkerte | Bed Claude vise, hvordan den har regnet. Overvej et script, se [Scripts](../bedre/scripts.md) |
| Scriptet fejler | Bed Claude vise fejlen. Er det et forkert kolonnenavn eller en manglende pakke? Skill'en skal sige: gæt aldrig, hvis scriptet fejler |
| Det virkede i går, men ikke i dag | Brugte du en ny chat begge gange? Har du rettet i mappen uden at uploade igen? |

## OpenCode

| Problem | Løsning |
| --- | --- |
| Agenten kan ikke se min skill | Tjek, at filen ligger i `.opencode/skills/<navn>/SKILL.md` og har en description. Start en ny samtale |
| `@navn` virker ikke | OpenCode bruger mappens navn, ikke `name`. Tjek store og små bogstaver |
| Agenten læser ikke mine ekstra filer | SKILL.md skal sige, at filerne skal læses |
| Scriptet kan ikke køre | Scripts kører på din computer i OpenCode. Er Python installeret? |
| Skill'en er blokeret | Tjek reglerne for `skill` i `opencode.json` |

## Når intet andet virker

1. Start en ny chat, og prøv igen.
2. Sammenlign din skill med [ledelsesnotat.zip](../filer/ledelsesnotat.zip), der virker.
3. Spørg Claude i en ny chat: "Her er min SKILL.md. Hvorfor bliver den ikke brugt, når jeg skriver [din prompt]?"
4. Skriv i Teams-kanalen med et skærmbillede af fejlen.
