# Scripts, når tal skal være rigtige

En skill kan indeholde kode, som Claude kører i stedet for at regne selv. Du behøver ikke kunne skrive koden. Du skal kunne forstå, hvornår et script er den rigtige løsning, og læse, hvad det gør.

## Hvorfor et script?

- **Ens resultat.** Scriptet regner på samme måde hver gang.
- **Færre fejl.** En sprogmodel kan regne forkert eller finde på et tal. Det gør et script ikke.
- **Det fylder ikke.** Scriptets kode læses ikke ind i samtalen. Kun resultatet gør.
- **Ægte tilfældighed.** Sprogmodeller er dårlige til at være tilfældige. Et script trækker ærligt lod.

## Eksempel 1: buzzword-bingo

Hent [buzzword-bingo.zip](../filer/buzzword-bingo.zip). Den kender du fra mandag i uge 2.

```text
buzzword-bingo/
  SKILL.md        hvornår og hvordan
  scripts/
    bingo.py      trækker lod og laver HTML-filen
  assets/
    ord.txt       ordlisten. Ret frit i den
```

SKILL.md siger, at Claude **ikke** selv må vælge ordene. Den skal køre scriptet:

```text
python scripts/bingo.py --antal 4 --fil bingo.html --titel "Buzzword-bingo"
```

Med `--seed` kan du få nøjagtig de samme plader igen. Det samme princip bruger du, når tal til en kunde skal kunne genskabes.

!!! example "Øvelse 1: bingo med dine egne ord"
    1. Upload `buzzword-bingo.zip` i Claude, og skriv i en ny chat:

        ```text
        Lav 4 plader til buzzword-bingo til vores mandagsmøde.
        ```

    2. Åbn HTML-filen. Notér det seed, Claude skriver.
    3. Bed om en ny runde med dine egne ord:

        ```text
        Lav 2 plader med 24 sætninger, som man hører på møder i min branche: [din branche].
        ```

    4. Læs `SKILL.md`. Hvor står det, at Claude ikke må ændre i scriptet, men skal lave en ny ordliste?

## Eksempel 2: krydstabel-tjek

Hent [krydstabel-tjek.zip](../filer/krydstabel-tjek.zip) og [ravnsoe-medarbejdere.csv](../filer/ravnsoe-medarbejdere.csv). Datafilen er fra værkstedet tirsdag i uge 2: 54 medarbejdere i boligselskabet Ravnsø.

Scriptet tæller en kolonne fordelt på grupper, skriver "skriv antal" ved grupper under 10 og fortæller, hvor mange der mangler et svar. SKILL.md siger:

```markdown
- Brug scriptets tal uændret. Skriv antal ved alle procenter.
- Fejler scriptet, så ret kolonnenavnet, og kør igen. Gæt aldrig et tal.
```

!!! example "Øvelse 2: tæl rigtigt"
    1. Upload `krydstabel-tjek.zip`. Start en ny chat, vedhæft `ravnsoe-medarbejdere.csv`, og skriv:

        ```text
        Hvor mange i hver afdeling har fået oplæring? Brug kolonnen har_faaet_oplaering.
        ```

    2. Tjek, at Claude kører scriptet og ikke regner selv.
    3. Sammenlign med facit.

??? success "Facit"
    | Afdeling | Ja | I alt | Andel |
    | --- | --- | --- | --- |
    | Administration | 1 | 6 | skriv antal |
    | Midt | 2 | 10 | 20 % |
    | Vest | 0 | 10 | 0 % |
    | Øst | 5 | 12 | 42 % |
    | I alt | 8 | 38 | 21 % |

    16 af de 54 har ikke svaret og er ikke talt med. Et godt svar nævner det, viser Administration som antal (1 af 6), og siger ikke, at afdelingen er årsagen til forskellen.

## Begrænsninger

| | Claude-appen | OpenCode |
| --- | --- | --- |
| **Hvor kører scriptet?** | I Claudes eget miljø, ikke på din computer | På din computer |
| **Hvad skal der til?** | Code execution and file creation slået til | Python installeret på din computer |
| **Pakker** | Kun dem, der allerede er installeret i miljøet | Dem, du selv har installeret |
| **Internet** | Regn ikke med det | Afhænger af dine indstillinger |

Begge eksempler bruger kun Pythons standardbibliotek og har ikke brug for internet. Det er en god regel for skills, du deler.

!!! warning "Læs et script, før du bruger det"
    Et script kan læse, skrive og slette filer. Brug kun scripts fra nogen, du stoler på, og læs dem først. Forstår du ikke, hvad et script gør, så bed Claude forklare det linje for linje i en chat, hvor skill'en **ikke** er slået til. Se [Sikkerhed](../del/sikkerhed.md).

!!! example "Tjekliste"
    - [ ] Jeg kan forklare, hvornår en skill skal have et script
    - [ ] Jeg har prøvet buzzword-bingo med mine egne ord
    - [ ] Jeg har fået krydstabel-tjek til at give samme tal som facit
    - [ ] Jeg ved, hvor et script kører i Claude-appen og i OpenCode
