# Styring og indbygget tjek

Ikke alle opgaver skal styres lige stramt. Og de bedste skills tjekker deres eget arbejde, før du ser det.

## Vælg, hvor fast styringen skal være

Tænk på det som en bred mark og en smal bro. På marken er der mange gode veje. På broen er der kun én.

| Frihed | Hvornår | Sådan skriver du | Eksempel |
| --- | --- | --- | --- |
| **Høj** | Der er mange gode løsninger | Principper og retning | "Giv tre forbedringer til konsulentprofilen set fra en indkøbers synsvinkel" |
| **Mellem** | Der er en foretrukken form | En skabelon, der må tilpasses | Ledelsesnotatet med fire faste afsnit |
| **Lav** | Fejl er dyre, og resultatet skal være ens hver gang | Præcise trin eller et script | Optælling af tal til en kunde, et fast filnavn |

En skill kan godt blande. `ledelsesnotat` har lav frihed for tallene (antal ved procenter), mellem frihed for formen (fire afsnit) og høj frihed for sproget.

!!! tip "Fejlen, de fleste laver"
    Mange styrer alt stramt "for en sikkerheds skyld". Så bliver resultatet stift og passer dårligt til opgaver, du ikke havde forudset. Styr stramt der, hvor fejl er dyre, og giv frihed resten af vejen.

## Tjekliste i svaret

Til opgaver i flere trin kan skill'en bede Claude kopiere en tjekliste ind i svaret og sætte kryds undervejs. Så kan du følge med og se, hvis et trin bliver sprunget over.

```markdown
## Arbejdsgang
Kopiér tjeklisten ind i dit svar, og sæt kryds undervejs:

- [ ] 1. Læs materialet, og skriv de tre vigtigste tal op
- [ ] 2. Find, hvad der mangler, og spørg mig
- [ ] 3. Skriv udkastet
- [ ] 4. Gennemgå udkastet med tjekliste.md
- [ ] 5. Ret, og gennemgå igen
```

## Feedback-løkke: lav, tjek, ret

Den bedste kvalitet får du, når skill'en indbygger et tjek og en rettelse, før du ser resultatet:

1. Lav udkastet.
2. Tjek det mod en tjekliste eller med et script.
3. Ret det, der fejler.
4. Tjek igen. Skriv til sidst, hvad der stadig ikke er i orden.

`ledelsesnotat` gør det allerede med `tjekliste.md`. Punkt 4 er vigtigt: Claude skal sige det, når noget ikke er opfyldt, i stedet for at lade som om, alt er fint.

```markdown
## Til sidst
Gennemgå notatet med tjekliste.md. Ret det, der ikke er opfyldt, og gennemgå igen.
Skriv under notatet, hvilke punkter der stadig ikke er opfyldt, og hvorfor.
```

## Spørg, før du gætter

En skill kan sige, hvornår Claude skal stoppe og spørge. Det er især vigtigt, når der mangler oplysninger, som kun du kender:

```markdown
## Før du skriver
Find ud af, hvem notatet er til, og hvilken beslutning de skal træffe.
Står det ikke i opgaven, så spørg, før du skriver.
```

!!! example "Øvelse: byg en arbejdsgang"
    Giv `ledelsesnotat` en tjekliste i fem trin, som Claude kopierer ind i svaret.

    1. Tilføj afsnittet `## Arbejdsgang` fra eksemplet ovenfor i din SKILL.md. Tilpas trinene til ledelsesnotatet.
    2. Ret afsnittet `## Til sidst`, så Claude retter og gennemgår igen.
    3. Pak, upload og test i en ny chat, men uden at sige, hvem notatet er til:

        ```text
        Lav et ledelsesnotat ud fra den vedhæftede fil.
        ```

    4. Spørger Claude, hvem notatet er til? Kan du se tjeklisten i svaret?

!!! example "Tjekliste"
    - [ ] Jeg kan forklare høj, mellem og lav frihed med et eksempel
    - [ ] Min skill har en tjekliste, som Claude kopierer ind i svaret
    - [ ] Min skill retter og gennemgår igen, før den afleverer
    - [ ] Min skill spørger, når en vigtig oplysning mangler
