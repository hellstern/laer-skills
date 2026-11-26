# Hvad er en skill?

En skill er en **opskrift på en arbejdsgang**, gemt som en mappe. Mappen indeholder altid en fil, der hedder `SKILL.md`. Den fortæller, hvad skill'en gør, hvornår den skal bruges, og hvordan opgaven skal løses.

Tænk på en ny kollega. Du kan forklare hende, hvordan I skriver ledelsesnotater, hver eneste gang hun skal skrive et. Eller du kan give hende en side med jeres skabelon, regler og et godt eksempel. Den side er en skill.

## Prompt, projekt eller skill?

Du kender allerede tre måder at give Claude instruktioner på. De løser forskellige problemer.

| | Prompt | Projekt | Skill |
| --- | --- | --- | --- |
| **Hvad** | Det, du skriver i chatten | Instruktioner og filer samlet ét sted | En mappe med en metode |
| **Bruges** | Én gang | I én sag eller hos én kunde | Igen og igen, på tværs af sager |
| **God til** | En opgave, du ikke skal lave igen | Viden, der hører til et sted: kundens materiale og baggrund | Den måde, du altid gør noget på: format, regler, tjek |
| **Kan deles** | Kopiér og indsæt | Inden for samme konto eller organisation | Som en ZIP-fil eller mappe, andre kan bruge |

**Tommelfingerregel:** skriver du den samme instruktion for tredje gang, er det en skill.

!!! info "Og AGENTS.md?"
    I OpenCode-kurset lavede du en `AGENTS.md`. Den svarer til projektinstruktioner: regler, der gælder for alt i én mappe, f.eks. "skriv altid på dansk". En skill er derimod en metode til én bestemt slags opgave, og den bliver kun hentet, når opgaven passer. Læs mere i OpenCode-kurset under [Faste instruktioner med AGENTS.md](https://hellstern.github.io/laer-opencode/arbejdsgange/agents-md/).

## Hvad gør en skill godt?

En skill er især god, når:

- **Opgaven går igen.** Ugens status, et mødereferat, et tilbud, et faktatjek.
- **Der er en rigtig måde at gøre det på.** Fire faste afsnit, antal ved procenter, kundens skabelon.
- **Fejl er dyre.** Tallene skal være rigtige, eller formen skal være ens hver gang.
- **Andre skal kunne gøre det samme.** Den bedste medarbejders metode kan blive alles metode.

En skill er dårlig til viden, der kun gælder én sag. Kundens baggrundsmateriale hører hjemme i et projekt, ikke i en skill.

## Skills, du allerede har bygget

| Skill | Uge | Hvad den gør |
| --- | --- | --- |
| `min-marp-stil` | 1 | Laver slides i din faste stil og dit design |
| `faktatjek` | 1 | Tjekker tal og påstande i en tekst mod en kildefil |
| `ledelsesnotat` | 2 | Skriver et notat på én side i fire faste afsnit |
| `adoptionsdiagnose` | 2 | Bruger teorien om AI-adoption som en fast metode |
| `jobsoeger` | 2 | Hjælper med jobsøgningen ud fra dine egne oplysninger |

!!! example "Øvelse: prompt, projekt eller skill?"
    Hvad ville du vælge til disse fem opgaver? Skriv dit svar, før du åbner facit.

    1. Et svar til en kunde, der har spurgt om én bestemt faktura
    2. Ugentlig status til styregruppen i samme format hver fredag
    3. Alt baggrundsmaterialet om kunden Tværsnit, som du skal bruge de næste tre uger
    4. Kundens regler for tone og fagord i alt, der sendes til kunden
    5. Et faktatjek af hver præsentation, før den vises

??? success "Facit"
    1. **Prompt.** Opgaven kommer ikke igen.
    2. **Skill.** Samme form hver uge.
    3. **Projekt.** Viden, der hører til én kunde.
    4. **Skill**, eller projektinstruktioner, hvis det kun er én kunde, og du altid arbejder i projektet. Arbejder flere kolleger for kunden, er en skill nemmest at dele.
    5. **Skill.** Det er præcis `faktatjek` fra uge 1.

!!! example "Tjekliste"
    - [ ] Jeg kan forklare, hvad en skill er, med mine egne ord
    - [ ] Jeg kender tommelfingerreglen om tredje gang
    - [ ] Jeg har fundet mindst én opgave fra mit eget arbejde, der burde være en skill
