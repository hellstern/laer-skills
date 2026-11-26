# Afsluttende opgave

Nu bygger du en skill til dit eget arbejde, fra idé til testet version. Brug det, du har lært i del 1 til 5. Opgaven tager 30 til 45 minutter.

## Opgaven

Byg en skill til en opgave, du selv går igen og igen med, eller som du vil kunne tilbyde en kunde. Test den, og aflever den med dit testark.

### Trin 1: Vælg opgaven (5 min)

Vælg en opgave, der går igen, og som har en rigtig måde at gøre det på. Forslag:

- Mødereferat med beslutninger, ansvarlige og frister
- Ugentlig status til en styregruppe
- Svar på en jobannonce ud fra dit CV
- Kort kundeanalyse før et første møde
- Feedback på et udkast ud fra faste kriterier
- Gennemgang af en AI-opgave hos en kunde: risiko, data og gevinst

### Trin 2: Byg den (15 min)

1. Lav en mappe i **Claude-skills** med skill'ens navn.
2. Brug [skabelonen](../opslag/skabeloner.md#skabelon-til-skillmd) til SKILL.md.
3. Skriv description med dine egne ord. Under 200 tegn.
4. Tilføj mindst én ekstra fil: et eksempel, en tjekliste eller en reference. Henvis til den fra SKILL.md.
5. Skriv version og dato nederst.

### Trin 3: Test den (15 min)

Brug [testark-skabelon.txt](../filer/testark-skabelon.txt).

1. **Triggertest:** 4 prompts, der skal ramme, og 2, der ikke skal. Hver i en ny chat.
2. **Med og uden:** én testopgave med og uden skill'en.
3. **Tjekpunkter:** 4 tjekpunkter til testopgaven, bedømt med bevis.
4. **Én rettelse:** ret det vigtigste, du fandt, og test igen.

### Trin 4: Sikkerhedstjek (5 min)

Gå dine egne filer igennem med de [seks punkter på siden Sikkerhed](sikkerhed.md). Er der navne, kundedata eller andet, der ikke må deles? Så fjern det.

### Trin 5: Aflever

Læg i Teams under **Skills**:

- ZIP-filen med din skill, med dit fornavn i filnavnet, f.eks. `moedereferat-anna.zip`
- Dit udfyldte testark

## Bedømmelse

Brug tjeklisten til at bedømme din egen skill, før du afleverer:

!!! example "Tjekliste til afleveringen"
    - [ ] Mappen og `name` har samme navn med små bogstaver og bindestreg
    - [ ] Description siger både hvornår og hvad, med mine egne ord, under 200 tegn
    - [ ] SKILL.md har rolle, fremgangsmåde eller format, regler og et tjek til sidst
    - [ ] Mindst én regel har en begrundelse
    - [ ] Der er mindst én ekstra fil, og SKILL.md siger, hvornår den skal læses
    - [ ] Triggertesten har prompts, der både skal og ikke skal ramme
    - [ ] Jeg har kørt mindst én testopgave med og uden skill
    - [ ] Mine tjekpunkter er bedømt med bevis
    - [ ] Jeg har rettet mindst én ting og testet igen
    - [ ] Der er ingen persondata, kundedata eller hemmeligheder i skill'en
    - [ ] Der står version, dato og ændring nederst i SKILL.md

!!! tip "Gør den også klar til OpenCode"
    Læg en kopi af mappen i `.opencode/skills` i et projekt, og test den der. Virker den begge steder, har du en skill, der følger standarden.
