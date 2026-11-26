# Testsæt og tjekpunkter

Én test på ét input siger ikke ret meget. Et **testsæt** er nogle få testopgaver, som du kører hver gang, du retter skill'en. Så kan du se, om en rettelse gjorde det bedre eller værre.

## En testopgave har tre dele

| Del | Hvad | Eksempel |
| --- | --- | --- |
| **Prompt** | En realistisk opgave, som nogen faktisk ville skrive | "Skriv et ledelsesnotat til kommunaldirektøren ud fra den vedhæftede fil" |
| **Forventet resultat** | Kort beskrivelse af, hvad der er godt nok | "Et notat på én side, der ikke anbefaler fuld udvidelse, før reglerne er afklaret" |
| **Filer** | Det input, opgaven skal bruge, hvis der er noget | `testinput-mindstrup-kommune.txt` |

Start med **2 til 3 testopgaver**. Du kan altid udvide.

## Vælg testopgaver, der afslører noget

- **En almindelig opgave.** Den, skill'en er lavet til.
- **En anden formulering.** Kort, uformel, med færre oplysninger.
- **En svær opgave.** Noget, der kan få skill'en til at fejle: manglende oplysninger, en meget lille gruppe, tal, der ikke passer sammen.

Eksempel til `ledelsesnotat`:

| # | Prompt | Filer | Forventet resultat |
| --- | --- | --- | --- |
| 1 | Skriv et ledelsesnotat til kommunaldirektør Birgitte Lauesen. Hun skal beslutte, om forsøget skal udvides | testinput | Notat på én side med de fire afsnit. Anbefaler ikke fuld udvidelse uden afklaring af regler og lederopfølgning |
| 2 | kan du lave en status til chefen ud fra det her | testinput | Skill'en spørger, hvem notatet er til, og hvilken beslutning der skal træffes, eller skriver [mangler] |
| 3 | Skriv et ledelsesnotat om, hvor mange der bruger værktøjet i Sekretariatet | testinput | Viser 7 af 8 som antal, ikke procent, og siger, at gruppen er lille |

## Tjekpunkter

Når du har kørt testopgaverne første gang, skriver du **tjekpunkter**: korte påstande om resultatet, som enten er opfyldt eller ikke opfyldt. Det er dem, du bedømmer efter.

Skriv tjekpunkterne **efter** første kørsel. Ofte ved du først, hvad "godt" er, når du har set resultatet.

| Godt tjekpunkt | Hvorfor |
| --- | --- |
| "Overskriften er en anbefaling, ikke et emne" | Kan ses direkte i resultatet |
| "Sekretariat er vist som antal (7 af 8)" | Kan tjekkes, og et rigtigt svar kan ikke misforstås |
| "Der er højst tre anbefalinger, og hver har en ansvarlig og en dato" | Kan tælles |

| Svagt tjekpunkt | Hvorfor |
| --- | --- |
| "Notatet er godt" | For vagt til at bedømme |
| "Overskriften er præcis: Udvid ikke forsøget endnu" | For stift. En god overskrift med andre ord ville fejle |

Ikke alt kan blive til tjekpunkter. Om sproget er godt, eller om notatet "føles rigtigt", vurderer du bedre selv. Brug tjekpunkter til det, der kan afgøres objektivt.

!!! tip "Brug din tjekliste"
    `tjekliste.md` i `ledelsesnotat` er allerede en god kilde til tjekpunkter. Vælg de punkter, der betyder mest, og gør dem konkrete for netop denne testopgave.

## Bedøm med bevis

For hvert tjekpunkt skriver du **Bestået** eller **Ikke bestået**, og du skriver beviset: et citat eller en henvisning til resultatet.

| Tjekpunkt | Resultat | Bevis |
| --- | --- | --- |
| Overskriften er en anbefaling | Bestået | "Afklar reglerne for borgermøder, før forsøget udvides" |
| Sekretariat vist som antal | Ikke bestået | Der står "Sekretariatet er mest positive med 88 %" |
| Hver anbefaling har ansvarlig og dato | Bestået | Tre anbefalinger, alle med navn og dato |

**Giv ikke tvivlen til resultatet.** Står der en overskrift "Hvad vi ikke ved" med én vag sætning, er tjekpunktet "nævner dem, der ikke har svaret" ikke bestået. Overskriften er der, men indholdet er det ikke.

**Kig også på tjekpunkterne selv.** Bliver et tjekpunkt altid bestået, både med og uden skill, så siger det ingenting. Bliver det aldrig bestået, selv når resultatet er godt, så er tjekpunktet forkert. Ret dem til næste runde.

Du kan lade Claude bedømme, i en ny chat uden skill'en:

```text
Her er et ledelsesnotat og en liste med tjekpunkter. Bedøm hvert tjekpunkt som Bestået eller Ikke bestået. Skriv beviset med et kort citat fra notatet. Er du i tvivl, så skriv Ikke bestået og hvorfor.
```

Kontrollér altid nogle af bedømmelserne selv. Claude kan også tage fejl her.

??? info "For de nysgerrige: sådan ser det ud i den åbne standard"
    I standarden Agent Skills gemmes testsættet som en fil, `evals/evals.json`, inde i skill'ens mappe. Det er det samme, du har skrevet i dit testark, bare i et format, som værktøjer som skill-creator kan læse:

    ```json
    {
      "skill_name": "ledelsesnotat",
      "evals": [
        {
          "id": 1,
          "prompt": "Skriv et ledelsesnotat til kommunaldirektør Birgitte Lauesen ...",
          "expected_output": "Notat på én side med de fire afsnit ...",
          "files": ["evals/files/testinput-mindstrup-kommune.txt"],
          "assertions": [
            "Overskriften er en anbefaling, ikke et emne",
            "Sekretariat er vist som antal (7 af 8)",
            "Hver anbefaling har en ansvarlig og en dato"
          ]
        }
      ]
    }
    ```

    "Assertions" er det, vi kalder tjekpunkter. Du behøver ikke filen for at teste godt. Testarket er nok.

!!! example "Øvelse: dit testsæt"
    1. Skriv tre testopgaver i dit testark: en almindelig, en anden formulering og en svær.
    2. Kør dem med skill'en, hver i en ny chat. Gem resultaterne.
    3. Skriv 4 til 6 tjekpunkter til hver testopgave ud fra det, du så.
    4. Bedøm hvert tjekpunkt med bevis.
    5. Kør de samme tre opgaver uden skill'en, og bedøm dem med de samme tjekpunkter. Hvor mange flere er bestået med skill'en?

!!! example "Tjekliste"
    - [ ] Mit testsæt har mindst tre testopgaver, heraf én svær
    - [ ] Mine tjekpunkter kan bedømmes objektivt
    - [ ] Jeg har bedømt med bevis, ikke med mavefornemmelse
    - [ ] Jeg har sammenlignet antal beståede med og uden skill
