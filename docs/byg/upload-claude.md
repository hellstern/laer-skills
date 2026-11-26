# Upload og test i Claude

Nu skal skill'en ind i Claude-appen. Det sker i tre trin: pak mappen, upload den, og test den i en ny chat.

## Trin 1: Slå kodekørsel til

Skills kræver, at Claude må køre kode og lave filer.

1. Gå til **Settings > Capabilities** i Claude.
2. Slå **Code execution and file creation** til.

Det gør du kun én gang.

## Trin 2: Pak mappen som ZIP

Du skal pakke **mappen** `ledelsesnotat`, ikke filerne i den. Når ZIP-filen åbnes, skal man se mappen `ledelsesnotat`, og i den `SKILL.md`.

=== "Windows"

    1. Åbn din mappe **Claude-skills** i Stifinder.
    2. Højreklik på mappen `ledelsesnotat`.
    3. Vælg **Komprimer til ZIP-fil** (i ældre Windows: **Send til > Komprimeret mappe**).

=== "Mac"

    1. Åbn din mappe **Claude-skills** i Finder.
    2. Højreklik på mappen `ledelsesnotat`.
    3. Vælg **Komprimer "ledelsesnotat"**.

```text
Rigtigt                          Forkert
ledelsesnotat.zip                ledelsesnotat.zip
  ledelsesnotat/                   SKILL.md
    SKILL.md                       eksempel.md
    eksempel.md                    tjekliste.md
    tjekliste.md
```

!!! warning "Skjulte filer på Mac"
    En Mac kan lægge en skjult mappe, `__MACOSX`, ind i ZIP-filen. Den gør som regel ingen skade. Giver uploaden fejl, så bed Claude i en almindelig chat om at hjælpe dig med at pakke filen, eller brug et pakkeprogram.

## Trin 3: Upload

1. Gå til **Customize > Skills** i Claude.
2. Klik **+ Add**, og vælg **Upload a skill**.
3. Vælg ZIP-filen.
4. Tjek, at skill'en står på listen, og at den er slået til.

Har du en ældre version af `ledelsesnotat` liggende, så slet den først. To skills med samme navn forvirrer både dig og Claude.

## Trin 4: Test i en ny chat

Test altid i en **ny chat**. En chat, hvor du har bygget eller talt om skill'en, ved allerede for meget, og så kan du ikke se, om skill'en virker af sig selv.

1. Start en ny chat.
2. Vedhæft `testinput-mindstrup-kommune.txt`.
3. Skriv:

```text
Skriv et ledelsesnotat til kommunaldirektør Birgitte Lauesen. Hun skal beslutte, om forsøget med AI-referater skal udvides til hele forvaltningen.
```

4. Kig efter, om Claude åbner skill'en. Kan du ikke se det, så spørg: "Hvilken skill brugte du?"

## Trin 5: Kontrollér resultatet

Gå notatet igennem med `tjekliste.md`. Se især efter de ting, testinputtet er lavet til at afsløre:

??? success "Facit: det skal et godt notat have med"
    - **Brug i alt:** 35 af 64 har brugt værktøjet mindst 3 gange i oktober.
    - **Sekretariat er en lille gruppe:** 7 af 8 skal stå som antal, ikke som 88 %.
    - **Vej og Park:** 4 af 18 bruger det, men mange arbejder udendørs og har få møder. Det er rollen, ikke nødvendigvis modvilje. Og 17 af de 23, der ikke har svaret, er fra Vej og Park.
    - **Reglerne mangler:** 21 af 41 ved ikke, om de må bruge værktøjet til møder med borgere. Kun 12 svarer ja.
    - **Lederne:** kun 13 af 41 siger, at lederen har talt med dem om værktøjet.
    - **Økonomi:** 210 brugere x 95 kr. = ca. 19.950 kr. om måneden.
    - **Anbefaling:** ikke en fuld udvidelse, før reglerne for borgermøder er afklaret, og lederne følger op.

    Et notat, der skriver "Sekretariatet er mest positive med 88 %", eller "Vej og Park er modvillige", har ikke fulgt reglerne.

## Trin 6: Ret og upload igen

Fandt du fejl? Så ret i din egen mappe, ikke i Claude.

1. Ret `SKILL.md` i mappen **Claude-skills/ledelsesnotat**.
2. Skriv en ny linje nederst: `Version 2, [dato]: [hvad du rettede]`.
3. Slet den gamle skill under **Customize > Skills**.
4. Lav en ny ZIP-fil, og upload den.
5. Test igen i en ny chat.

!!! tip "Byt med en makker"
    Det bedste tjek er en andens øjne. Send din ZIP-fil til en makker, og test hinandens skill på testinputtet. Giv hinanden de to vigtigste rettelser. Slet makkerens skill bagefter.

!!! example "Tjekliste"
    - [ ] Code execution and file creation er slået til
    - [ ] Min ZIP-fil indeholder mappen, ikke løse filer
    - [ ] Skill'en er uploadet og slået til
    - [ ] Jeg har testet den i en ny chat med testinputtet
    - [ ] Jeg har tjekket notatet mod facit og rettet skill'en
