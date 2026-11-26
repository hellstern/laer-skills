# Hvor virker skills?

Skills følger en åben standard, [Agent Skills](https://agentskills.io/). Det betyder, at den samme mappe med en `SKILL.md` virker i flere værktøjer. Men værktøjerne finder skills forskellige steder.

| Værktøj | Hvor skill'en skal ligge | Sådan bruges den |
| --- | --- | --- |
| **Claude-appen** (claude.ai, desktop og mobil) | Uploadet som ZIP under **Customize > Skills** | Claude henter den selv, når opgaven passer |
| **OpenCode** | `.opencode/skills/<navn>/SKILL.md` i projektet, eller `~/.config/opencode/skills/<navn>/SKILL.md` for alle projekter | Agenten henter den selv, eller du skriver `@navn` |
| **Claude Code** | `.claude/skills/<navn>/SKILL.md` i projektet, eller `~/.claude/skills/<navn>/SKILL.md` for alle projekter | Claude henter den selv, eller du skriver `/navn` |
| **Claude API** | Uploadet via API'et | Til udviklere, der bygger egne løsninger |

!!! tip "Én mappe til både Claude Code og OpenCode"
    OpenCode leder også i `.claude/skills` og `.agents/skills`. Lægger du dine skills i `.claude/skills` i et projekt, virker de altså i både Claude Code og OpenCode.

## Skills synkroniseres ikke af sig selv

En skill, du har uploadet i Claude-appen, ligger ikke automatisk i OpenCode, og omvendt. Derfor er din mappe **Claude-skills** originalen:

1. Ret altid i din egen mappe.
2. Til Claude-appen: lav en ny ZIP-fil, og upload igen.
3. Til OpenCode: kopiér mappen ind i projektets `.opencode/skills`.

## Hvad koster det?

| Værktøj | Skills på en gratis konto? |
| --- | --- |
| Claude-appen | Ja, på alle planer, når **Code execution and file creation** er slået til |
| OpenCode | Ja. Programmet er gratis, og du kan bruge de gratis modeller |
| Claude Code | Kræver et betalt Claude-abonnement eller API-adgang |

På Claude Team og Enterprise kan en administrator desuden lægge skills ud til alle i organisationen. Det kommer vi tilbage til i [Skills hos en kunde](../del/hos-kunden.md).

!!! warning "Små forskelle mellem værktøjerne"
    Standarden er fælles, men detaljerne er ikke helt ens. Claude-appen er strengest: Den afviser felter i frontmatter, den ikke kender, og dens hjælpeside nævner en grænse på 200 tegn for description. Holder du dig til `name` og en kort `description`, virker din skill alle steder.

!!! example "Øvelse: hvad har du slået til?"
    Åbn Claude-appen, og gå til **Customize > Skills**. Hvilke skills har du? Er de slået til? Skriv derefter i en ny chat:

    ```text
    Hvilke skills har du adgang til lige nu? Skriv navn og én linje om hver.
    ```

    Passer svaret med det, du kan se under Customize? Mangler `min-marp-stil` eller `faktatjek` fra uge 1, så hent dem igen i Teams, eller hent [faktatjek.zip](../filer/faktatjek.zip) her.

!!! example "Tjekliste"
    - [ ] Jeg ved, hvor en skill skal ligge i Claude-appen og i OpenCode
    - [ ] Jeg ved, at min egen mappe er originalen
    - [ ] Jeg har tjekket, hvilke skills jeg har slået til i Claude-appen
