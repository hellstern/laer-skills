# Skills, der arbejder sammen

Claude kan bruge flere skills i den samme opgave. Det giver små skills, der hver gør én ting godt, i stedet for én stor skill, der kan alt.

## Små skills er nemmere

| Én stor skill | Flere små skills |
| --- | --- |
| Svær at teste: hvad er det, der fejler? | Hver skill kan testes for sig |
| Lang SKILL.md, der fylder hver gang | Kun de skills, opgaven har brug for, bliver læst |
| Én rettelse kan ødelægge noget andet | Du retter én ting ad gangen |
| Svær at dele: modtageren skal have det hele | Kolleger tager de dele, de har brug for |

Fra uge 2 kender du et lille team:

- `krydstabel-tjek` laver tallene
- `ledelsesnotat` skriver notatet
- `faktatjek` tjekker notatet mod kilden

## Sådan hjælper du det på vej

Skills kan ikke kalde hinanden direkte. Men Claude kan kombinere dem, og du kan hjælpe ved at skrive det i SKILL.md:

```markdown
## Når du har en datafil
Er der en CSV-fil i opgaven, og er skill'en krydstabel-tjek tilgængelig, så brug den til tallene.
Når notatet er skrevet, så faktatjek alle tal mod datafilen.
```

Skriv "hvis den er tilgængelig". Så virker skill'en også hos en kollega, der ikke har de andre.

!!! example "Øvelse: kæd tre skills"
    1. Sørg for, at `ledelsesnotat`, `krydstabel-tjek` og [faktatjek](../filer/faktatjek.zip) er uploadet og slået til.
    2. Start en ny chat, vedhæft `ravnsoe-medarbejdere.csv`, og skriv:

        ```text
        Lav et ledelsesnotat til direktionen i Ravnsø om, hvorfor så få bruger den nye app. Tallene skal være rigtige.
        ```

    3. Bliver alle tre skills brugt? Hvis ikke, hvad skal der stå i SKILL.md for `ledelsesnotat`, for at det sker hver gang?
    4. Tilføj afsnittet ovenfor i din SKILL.md, og test igen.

## Lad Claude hjælpe dig med at bygge den

Anthropic har en skill, der hedder **skill-creator**. Den hjælper dig med at bygge nye skills og forbedre dem, du har.

1. Gå til **Customize > Skills**, og slå **skill-creator** til. Den ligger blandt Anthropics egne skills.
2. Skriv i en ny chat:

```text
Jeg vil lave en skill til [din opgave]. Stil mig spørgsmål om, hvordan jeg gør i dag, og lav en skill i det rigtige format.
```

3. Upload gerne skabeloner og eksempler, du allerede bruger.

Du bestemmer stadig reglerne. Læs det, Claude laver, og ret det til, før du uploader. skill-creator kan også hjælpe med at teste, se [Forbedringsløkken](../test/forbedring.md).

!!! tip "I OpenCode"
    I OpenCode kan du bare bede agenten om at lave skill'en: "Lav en skill i .opencode/skills, der skriver mødereferater med beslutninger og handlinger. Stil mig spørgsmål først." Læs filen igennem bagefter.

!!! example "Tjekliste"
    - [ ] Jeg kan forklare, hvorfor små skills er bedre end én stor
    - [ ] Jeg har fået to eller tre skills til at arbejde sammen
    - [ ] Jeg har prøvet skill-creator eller bedt OpenCode lave en skill
