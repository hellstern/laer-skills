# Forbedringsløkken

Nu har du tre kilder til, hvad der skal rettes:

| Kilde | Fortæller dig |
| --- | --- |
| **Ikke beståede tjekpunkter** | Konkrete huller: et trin mangler, en regel er uklar, en situation er ikke dækket |
| **Din egen vurdering** | Bredere problemer: forkert tilgang, dårlig struktur, teknisk rigtigt, men ikke brugbart |
| **Det, Claude gjorde undervejs** | Hvorfor det gik galt: sprang den et trin over? Brugte den tid på noget unødvendigt? |

## Løkken

1. **Saml det, du har fundet.** Ikke beståede tjekpunkter og dine egne noter fra testarket.
2. **Ret skill'en.** Selv, eller med hjælp fra Claude.
3. **Gem den gamle version.** Kopiér mappen, før du retter, så du kan sammenligne.
4. **Kør hele testsættet igen** i nye chats. Både triggertest og testopgaver.
5. **Sammenlign med forrige runde.** Blev det bedre? Blev noget andet dårligere?

Gentag, indtil du er tilfreds. Stop, når resultaterne er gode, når dine egne noter er tomme, eller når rettelserne ikke længere gør en forskel.

## Fire råd til rettelserne

**Ret det generelle, ikke kun testopgaven.** Skill'en skal virke på mange opgaver, ikke kun dine tre. Fejlede den på Sekretariatet, så er rettelsen ikke "Sekretariat skal vises som antal", men en regel om alle små grupper.

**Hold skill'en slank.** Færre, bedre instruktioner virker ofte bedre end mange regler. Bliver resultaterne ikke bedre, selv om du tilføjer regler, så prøv at fjerne nogle. Regler, der altid bliver fulgt, også uden skill'en, kan ofte slettes.

**Forklar hvorfor.** "Gør X, fordi Y ellers sker" virker bedre end "gør ALTID X". Se [Skriv instruktionerne](../byg/instruktioner.md).

**Saml gentaget arbejde i et script.** Laver Claude den samme beregning eller den samme fil hver gang, er det et tegn på, at det skal være et script i skill'en. Se [Scripts](../bedre/scripts.md).

## Lad Claude foreslå rettelserne

Giv Claude din SKILL.md, de ikke beståede tjekpunkter og dine noter, i en ny chat uden skill'en:

```text
Her er min skill (SKILL.md), og her er resultatet af min test: tjekpunkter, der ikke blev bestået, og mine egne noter. Foreslå rettelser til SKILL.md. Ret det generelle problem, ikke kun testopgaverne. Hold skill'en kort, og fjern hellere en regel end at tilføje tre. Forklar kort hver rettelse.
```

Du bestemmer, hvilke rettelser du tager med.

!!! tip "skill-creator kan gøre meget af det for dig"
    Anthropics skill **skill-creator** kan køre testopgaver med og uden skill, bedømme tjekpunkter, sammenligne versioner og foreslå en bedre description. Slå den til under Customize > Skills, og skriv: "Hjælp mig med at teste og forbedre min skill ledelsesnotat." Den er mest brugbar i Claude Code og på betalte planer, hvor den kan køre mange test, men idéerne er de samme som i dit testark.

## Versioner

Skriv nederst i SKILL.md, hvad du har rettet:

```markdown
---
Version 1, 2. november 2026: første version
Version 2, 2. november 2026: regel om små grupper efter test hos makker
Version 3, 28. november 2026: ordliste, arbejdsgang og bedre description efter triggertest
```

Gem testarket sammen med skill'en. Så kan du, eller en kollega, teste den næste version på samme måde.

!!! example "Øvelse: én runde i løkken"
    1. Kopiér din mappe `ledelsesnotat` til `ledelsesnotat-gammel`.
    2. Brug prompten ovenfor til at få forslag til rettelser. Vælg højst tre.
    3. Ret SKILL.md, og skriv en ny version nederst.
    4. Kør triggertesten og testsættet igen. Udfyld kolonnen **Runde 2** i testarket.
    5. Blev det bedre? Skriv én sætning i testarket om, hvad der ændrede sig.

!!! example "Tjekliste"
    - [ ] Jeg har gemt den gamle version, før jeg rettede
    - [ ] Jeg har rettet det generelle problem, ikke kun testopgaven
    - [ ] Jeg har kørt hele testsættet igen og sammenlignet
    - [ ] Der står version, dato og ændring nederst i SKILL.md
