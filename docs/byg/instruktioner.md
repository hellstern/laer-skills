# Skriv instruktionerne

Under frontmatter skriver du instruktionerne. Det er dem, Claude følger, når skill'en er valgt. Skriv dem, som du ville forklare det til en dygtig ny kollega: kort, konkret og med begrundelse, hvor reglen ikke er indlysende.

## En god opbygning

De fleste skills kan bruge den samme opbygning:

| Afsnit | Indhold | Eksempel fra ledelsesnotat |
| --- | --- | --- |
| **Rolle og læser** | Hvem skriver Claude for, og hvad skal læseren kunne bagefter? | "Du skriver for en travl direktør, der skal kunne træffe en beslutning efter to minutters læsning." |
| **Før du går i gang** | Hvad skal Claude finde ud af først? Hvornår skal den spørge? | "Står det ikke i opgaven, hvem notatet er til, så spørg, før du skriver." |
| **Fremgangsmåde eller format** | Trinene eller resultatets faste form | De fire afsnit |
| **Regler** | Det, der altid skal holdes | "Grupper under 10 personer: skriv antal, ikke procent." |
| **Til sidst** | Tjek, før resultatet afleveres | "Gennemgå notatet med `tjekliste.md`." |

## Sådan skriver du regler, der bliver fulgt

**Skriv, hvad Claude skal gøre, ikke kun hvad den ikke må.** "Skriv antal ved alle procenter, f.eks. 6 af 9 (67 %)" virker bedre end "Undgå procenter alene".

**Giv en begrundelse.** "Skriv antal ved procenter, fordi små grupper ellers ser større ud, end de er" virker bedre end "SKAL skrive antal". Med begrundelsen kan Claude også håndtere situationer, du ikke har forudset.

**Vis et eksempel.** En god overskrift og en dårlig overskrift siger mere end en lang forklaring: "Lederne skal følge op, før vi køber mere træning", ikke "Status på app'en".

**Sig, hvad der skal ske, når noget mangler.** "Skriv [mangler], hvor noget mangler." Ellers finder Claude måske selv på noget.

**Hold det kort.** Alt i SKILL.md bliver læst, hver gang skill'en bruges. Lange forklaringer, eksempler og ordlister lægger du i ekstra filer. Det kommer i [del 3](../bedre/ekstra-filer.md).

!!! warning "Stærke ord hjælper ikke"
    Det er fristende at skrive VIGTIGT, ALTID og ALDRIG med store bogstaver. Det gør sjældent reglen bedre fulgt. Det gør derimod Claude stiv i situationer, hvor reglen ikke passer. Skriv hellere, hvorfor reglen findes.

!!! example "Øvelse: udfyld startskabelonen"
    Åbn `ledelsesnotat/SKILL.md`. Den har felter i `[ ]`, du skal udfylde.

    1. Læs først `eksempel.md` og `tjekliste.md`. De er færdige, og de viser, hvad skill'en skal kunne.
    2. Udfyld alle felter i `[ ]`. Brug gerne Claude til at foreslå formuleringer, men du bestemmer reglerne.
    3. Tilføj **én regel**, som du selv synes, et godt notat skal følge.
    4. Tjek, at SKILL.md henviser til både `eksempel.md` og `tjekliste.md`.
    5. Skriv nederst: `Version 1, [dato]`.

??? success "Sammenlign med den færdige version"
    Hent [ledelsesnotat.zip](../filer/ledelsesnotat.zip), og sammenlign. Den har blandt andet disse regler:

    - Højst én side, ca. 300 ord
    - Grupper med under 10 personer: skriv antal, ikke procent
    - Skriv aldrig, at noget er årsagen, hvis data kun viser en sammenhæng
    - Ingen fagudtryk, som en direktør skal slå op
    - Har jeg givet dig en datafil, så regn tallene ud fra filen, og skriv kort under notatet, hvordan du har regnet

    Din version behøver ikke være ens. Men har du ingen regel om små grupper og ingen om sammenhæng og årsag, så overvej at tilføje dem. Testinputtet er lavet til at afsløre netop de to fejl.

!!! example "Tjekliste"
    - [ ] Alle felter i `[ ]` er udfyldt
    - [ ] Instruktionerne siger, hvem der læser notatet
    - [ ] Mindst én regel har en begrundelse
    - [ ] SKILL.md henviser til `eksempel.md` og `tjekliste.md`
    - [ ] Der står version og dato nederst
