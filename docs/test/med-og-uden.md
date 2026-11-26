# Med og uden skill

At skill'en bliver brugt, betyder ikke, at den gør en forskel. Claude skriver måske et lige så godt notat uden. Den eneste måde at vide det på er at sammenligne.

## Grundidéen

Kør den samme opgave to gange:

1. **Uden skill.** Slå skill'en fra under Customize > Skills. Det er din **baseline**: det, Claude kan i forvejen.
2. **Med skill.** Slå den til igen, og kør præcis den samme opgave i en ny chat.

Forskellen er det, din skill bidrager med.

| | Uden skill | Med skill |
| --- | --- | --- |
| Prompt | Den samme | Den samme |
| Filer | De samme | De samme |
| Chat | Ny | Ny |
| Model | Den samme | Den samme |

!!! info "Forbedrer du en skill, du allerede har?"
    Så er baseline den **gamle version**, ikke "ingen skill". Gem en kopi af den gamle mappe, f.eks. `ledelsesnotat-v2`, før du retter. Så kan du sammenligne version 2 og version 3 på de samme opgaver.

## Hvad skal du kigge efter?

Kig efter forskelle, der betyder noget for læseren, ikke efter, om teksten er pænere:

- Følger resultatet den form, skill'en kræver?
- Er der regler, som kun bliver fulgt med skill'en?
- Er der fejl, som kun opstår uden skill'en, eller kun med?
- Hvad koster skill'en? Tager det meget længere tid, eller bruger det meget mere af din brugsgrænse?

Det sidste er vigtigt. En skill, der gør resultatet meget bedre, men bruger dobbelt så meget, er en anden afvejning end en, der er både bedre og billigere.

!!! tip "Bliv ikke snydt af det, der altid virker"
    Følger Claude en regel både med og uden skill, så gør reglen ingen forskel. Den kan måske slettes, så skill'en bliver kortere. Det er de regler, der kun bliver fulgt **med** skill'en, der er skill'ens værdi.

## Blind sammenligning

Vil du være helt ærlig over for dig selv, så lad en anden vurdere. Giv en makker de to notater uden at sige, hvilket der er lavet med skill'en, og spørg: "Hvilket ville en travl direktør helst have? Hvorfor?"

Du kan også bede Claude om det, i en ny chat uden skill'en:

```text
Her er to ledelsesnotater, A og B, skrevet ud fra de samme tal. Hvilket er bedst for en travl direktør, der skal træffe en beslutning? Vurder overskrift, struktur, tal og anbefalinger. Begrund kort, og vælg ét.
```

Skriv ikke, hvilket der er lavet med skill'en. Så vurderer Claude teksten og ikke din forventning.

!!! example "Øvelse: med og uden"
    1. Slå `ledelsesnotat` fra. Start en ny chat, vedhæft testinputtet, og skriv:

        ```text
        Skriv et ledelsesnotat til kommunaldirektør Birgitte Lauesen. Hun skal beslutte, om forsøget med AI-referater skal udvides til hele forvaltningen.
        ```

    2. Gem svaret som `uden.md`.
    3. Slå skill'en til. Kør den samme prompt i en ny chat, og gem svaret som `med.md`.
    4. Udfyld afsnittet **Med og uden** i dit testark: tre forskelle, der betyder noget for direktøren.
    5. Lav en blind sammenligning med en makker eller med Claude.

!!! example "Tjekliste"
    - [ ] Jeg har kørt den samme opgave med og uden skill
    - [ ] Jeg har fundet de regler, der kun bliver fulgt med skill'en
    - [ ] Jeg har lavet en blind sammenligning
    - [ ] Jeg har noteret, om skill'en koster mere tid eller mere af brugsgrænsen
