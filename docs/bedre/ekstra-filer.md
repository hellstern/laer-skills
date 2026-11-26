# Ekstra filer

Alt i SKILL.md bliver læst, hver gang skill'en bruges. Ekstra filer bliver kun læst, når SKILL.md siger det. Derfor skal det lange ud af SKILL.md.

## De tre slags ekstra filer

| Mappe | Indhold | Eksempel |
| --- | --- | --- |
| `references/` | Viden, Claude slår op i | Kundens ordliste, regler for data, en faglig model |
| `assets/` | Filer, der bruges i resultatet | En Word-skabelon, et Marp-tema, en ordliste til bingo |
| `scripts/` | Kode, Claude kører | Et script, der tæller tal i en CSV-fil |

Små skills behøver ikke mapperne. `ledelsesnotat` har bare `eksempel.md` og `tjekliste.md` ved siden af SKILL.md. Det er helt fint.

## Henvis til filen, og sig hvornår

Claude åbner ikke ekstra filer af sig selv. SKILL.md skal sige, **hvilken fil** og **hvornår**:

```markdown
## Kundens fagord
Læs references/fagord.md, før du skriver noget til kunden.

## Data
Er der persondata i opgaven, så læs references/regler-for-data.md først.
```

Tre gode vaner:

- **Kun ét niveau.** SKILL.md henviser til filerne. Filerne henviser ikke videre til andre filer. Ellers risikerer du, at Claude kun læser en del.
- **Indholdsfortegnelse i lange filer.** Er en fil over ca. 100 linjer, så start den med en kort oversigt, så Claude kan finde det rigtige sted.
- **SKILL.md under ca. 500 linjer.** Bliver den længere, så flyt mere ud.

## Eksempler: vis formen

Det, Claude skal efterligne, er bedst at vise frem for at beskrive. Et godt eksempel på input og output siger mere end ti regler.

Skriv altid, hvad Claude skal bruge eksemplet til:

```markdown
Se eksempel.md for et notat, der lever op til reglerne. Brug formen, ikke indholdet.
```

Uden "brug formen, ikke indholdet" kan Claude finde på at kopiere tal eller navne fra eksemplet. Det er derfor, eksemplet i `ledelsesnotat` handler om en helt anden virksomhed end testinputtet.

## Skabeloner: brug kundens egen fil

Skal resultatet ligne kundens dokumenter, så læg kundens skabelon i `assets/`, og skriv:

```markdown
Brug assets/skabelon.docx som udgangspunkt. Bevar logo, skrifttyper og farver.
```

!!! warning "Kun skabeloner, du må dele"
    En skabelon fra en kunde kan indeholde navne, logoer og interne oplysninger. Læg kun filer i en skill, som du har lov til at dele med alle, der får skill'en.

!!! example "Øvelse: tilføj en ordliste"
    Direktører skal ikke slå fagudtryk op. Giv `ledelsesnotat` en ordliste.

    1. Lav mappen `references` i `ledelsesnotat`.
    2. Lav filen `references/fagord.md` med fem ord, en direktør ikke skal møde, og hvad der skal stå i stedet. Fx:

        ```markdown
        # Fagord, vi ikke bruger i ledelsesnotater

        | Undgå | Skriv i stedet |
        | --- | --- |
        | adoption | brug |
        | KPI | målepunkt |
        | stakeholder | dem, det berører |
        | onboarding | introduktion |
        | use case | opgave |
        ```

    3. Tilføj i SKILL.md under Regler: `Læs references/fagord.md, og brug ordene i højre kolonne.`
    4. Skriv `Version 3, [dato]: ordliste tilføjet` nederst, pak, upload og test i en ny chat.

    Bruger notatet ordet "adoption"? Så virker henvisningen ikke. Tjek stavningen af filnavnet.

!!! example "Tjekliste"
    - [ ] Jeg kender forskellen på references, assets og scripts
    - [ ] Min SKILL.md siger, hvornår hver ekstra fil skal læses
    - [ ] Mit eksempel siger "brug formen, ikke indholdet"
    - [ ] Jeg har tilføjet en ordliste og testet, at den bliver brugt
