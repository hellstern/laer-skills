# Lær skills

**Et praktisk kursus i at bygge, teste og dele skills, for dig, der ikke er udvikler.**

Du har allerede bygget skills på forløbet: `min-marp-stil` og `faktatjek` i uge 1, `ledelsesnotat` og `adoptionsdiagnose` i uge 2. Dette kursus samler det hele ét sted, så du kan repetere i dit eget tempo, slå op, når du sidder med en ny skill, og komme et skridt videre med test og sikkerhed.

En **skill** er en mappe med en opskrift. Den fortæller Claude, eller en agent som OpenCode, hvordan du vil have en bestemt opgave løst. Du skriver opskriften én gang, og så bliver den brugt, hver gang opgaven passer. Du skal ikke kunne kode. En skill er almindelig tekst.

[Start med grundbegreberne](grund/index.md){ .md-button .md-button--primary }
[Vælg dit forløb](forside/saadan-bruger-du-kurset.md){ .md-button }

## Hvad du kan efter kurset

- Forklare, hvad en skill er, og hvornår en skill er bedre end en prompt eller et projekt
- Skrive en description, der gør, at skill'en bliver brugt på de rigtige opgaver
- Bygge en skill med eksempler, tjeklister og et script
- Bruge den samme skill i Claude-appen og i OpenCode
- Teste en skill systematisk: bliver den brugt, og er resultatet bedre end uden?
- Læse en skill, du ikke selv har skrevet, og se, om den er sikker at bruge
- Forklare en kunde, hvordan skills skal styres i en organisation

## Kursets opbygning

<div class="grid" markdown>

<div class="kort" markdown>
[1. Grundbegreber](grund/index.md)

Hvad en skill er, hvordan Claude læser den, og hvor den virker. Ca. 45 minutter.
</div>

<div class="kort" markdown>
[2. Byg en skill](byg/index.md)

Byg `ledelsesnotat` fra startskabelonen, og brug den i Claude og OpenCode. Ca. 1¼ time.
</div>

<div class="kort" markdown>
[3. Gør den bedre](bedre/index.md)

Ekstra filer, indbygget tjek, scripts og skills, der arbejder sammen. Ca. 1¼ time.
</div>

<div class="kort" markdown>
[4. Test og evaluering](test/index.md)

Triggertest, med og uden skill, testsæt og forbedringsløkken. Ca. 1¼ time.
</div>

<div class="kort" markdown>
[5. Del og brug](del/index.md)

Sikkerhed, skills hos en kunde og en afsluttende opgave. Ca. 1¼ time.
</div>

<div class="kort" markdown>
[6. Opslag](opslag/index.md)

Ordliste, felter, skabeloner, fejlfinding og kilder. Til når du har brug for det.
</div>

</div>

!!! abstract "Den røde tråd: én skill, der bliver bedre og bedre"
    Du følger den samme skill, `ledelsesnotat`, gennem del 2 til 4. Den starter som en tom skabelon og ender som en testet skill, du kan give videre.

    | Del | Du gør | Skill'en er |
    | --- | --- | --- |
    | 2 | Skriver description og instruktioner, tester og retter | Første versioner: virker på testinputtet |
    | 3 | Tilføjer ordliste, arbejdsgang og samarbejde med andre skills | Mere stabil, og tallene er rigtige |
    | 4 | Tester den systematisk og retter | Testet og klar til at dele |
    | 5 | Laver en skill til dit eget arbejde | Din egen skill, testet efter samme metode |

!!! warning "Inden du går i gang"
    Læg aldrig personoplysninger, kundedata, adgangskoder eller fortrolige tal i en skill. En skill bliver ofte delt videre. Alle øvelsesdata på kurset er opdigtede.

!!! info "Om kurset"
    Kurset er skrevet af Azanta til deltagerne på vores AI-forløb. Det bygger på materialet fra uge 1 og 2, på Anthropics dokumentation om skills i Claude og Claude Code, på [OpenCodes dokumentation](https://opencode.ai/docs/skills/) og på den åbne standard [Agent Skills](https://agentskills.io/). Det er bygget på samme måde som vores [OpenCode-kursus](https://hellstern.github.io/laer-opencode/). Menuer og grænser ændrer sig løbende, så tjek altid den officielle dokumentation, hvis noget ser anderledes ud.
