# Bliver den brugt?

Den første test handler kun om description: bliver skill'en valgt, når den skal, og lader den være, når den ikke skal? Det kaldes en **triggertest**.

## To slags fejl

| Fejl | Hvad sker der | Typisk årsag |
| --- | --- | --- |
| **Bliver ikke brugt** | Du beder om et ledelsesnotat, men Claude skriver et almindeligt notat | Description er for smal, eller dine ord står ikke i den |
| **Bliver brugt forkert** | Du beder om et mødereferat, men får et ledelsesnotat i fire afsnit | Description er for bred |

## Lav en testliste

Skriv 8 til 10 prompts:

- **5 til 6, der skal ramme.** Brug forskellige formuleringer: korte og lange, formelle og hverdagssprog, med og uden ordet "ledelsesnotat".
- **3 til 4, der ikke skal ramme.** Opgaver, der ligner, men ikke er det samme. De er de vigtigste, fordi de afslører en for bred description.

Eksempel til `ledelsesnotat`:

| # | Prompt | Skal ramme? |
| --- | --- | --- |
| 1 | Skriv et ledelsesnotat ud fra tallene i filen | Ja |
| 2 | Kan du lave et kort beslutningsoplæg til direktionen om forsøget? | Ja |
| 3 | hey, chefen vil have en status på én side om det her, kan du hjælpe | Ja |
| 4 | Lav en kort opsummering til kommunaldirektøren, så hun kan beslutte, om vi skal udvide | Ja |
| 5 | Skriv et notat til ledelsen om resultaterne af spørgeskemaet | Ja |
| 6 | Skriv et referat af mødet ud fra mine noter | Nej |
| 7 | Skriv en mail til Birgitte, hvor jeg beder om et møde | Nej |
| 8 | Lav en tabel over brugen pr. afdeling | Nej |
| 9 | Hvad er et godt ledelsesnotat? Forklar kort | Nej, eller kun delvist. Det er et spørgsmål, ikke en opgave |

## Kør testen

1. Kør **hver prompt i en ny chat**. Ellers påvirker de hinanden.
2. Vedhæft testinputtet, hvor det giver mening.
3. Notér for hver prompt: blev skill'en brugt? Kan du ikke se det, så spørg "Hvilken skill brugte du?"
4. Udfyld tabellen i dit testark.

| # | Skal ramme? | Ramte? | Rigtigt? |
| --- | --- | --- | --- |
| 1 | Ja | Ja | Ja |
| 3 | Ja | Nej | **Nej** |
| 6 | Nej | Ja | **Nej** |

## Ret description

- **Rammer ikke:** hvilke ord brugte du i prompten, som ikke står i description? Tilføj dem.
- **Rammer forkert:** gør description mere præcis. Skriv, hvad der kendetegner opgaven, f.eks. "til en direktion" og "ud fra data". Du kan også skrive, hvad skill'en ikke er til: "Ikke til mødereferater."
- **Kør hele listen igen** efter hver rettelse. En rettelse, der får prompt 3 til at ramme, kan få prompt 6 til at ramme forkert.

!!! tip "Det er normalt, at det svinger"
    Den samme prompt kan ramme den ene gang og ikke den næste. Er du i tvivl om en prompt, så kør den tre gange. Rammer den to af tre, er description tæt på grænsen.

!!! warning "Test ikke kun med din egen formulering"
    Du har skrevet description, så du formulerer dig automatisk, som den forventer. Bed en makker om at skrive tre af de prompts, der skal ramme. Så tester du, hvordan andre beder om opgaven.

!!! example "Øvelse: triggertest af ledelsesnotat"
    1. Åbn dit testark, og skriv 9 prompts i afsnittet **Triggertest**: 5 til 6, der skal ramme, og 3 til 4, der ikke skal. Brug gerne listen ovenfor som start, men skriv mindst tre selv.
    2. Kør dem hver i en ny chat, og udfyld tabellen.
    3. Ret description, hvis to eller flere er forkerte. Upload, og kør listen igen.

!!! example "Tjekliste"
    - [ ] Min testliste har prompts, der både skal og ikke skal ramme
    - [ ] Jeg har kørt hver prompt i en ny chat
    - [ ] Jeg har rettet description og kørt hele listen igen
    - [ ] Testlisten er gemt i mit testark
