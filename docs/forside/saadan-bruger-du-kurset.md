# Sådan bruger du kurset

Kurset er bygget som en trappe. Hver side har en kort forklaring, en øvelse og en tjekliste, så du kan se, om du er klar til næste trin. Du kan også springe direkte til det, du har brug for.

## Vælg dit forløb

| Forløb | Indhold | Tid |
| --- | --- | --- |
| **Hurtig repetition** | Del 1 + [Skriv en god description](../byg/description.md) + [Bliver den brugt?](../test/triggertest.md) | Ca. 1½ time |
| **Grundforløb** | Del 1, 2 og 3 | Ca. 3¼ time |
| **Hele vejen** | Del 1 til 5 med afsluttende opgave | Ca. 6 timer |
| **Konsulent** | Del 1, [Testsæt og tjekpunkter](../test/testsaet.md), [Sikkerhed](../del/sikkerhed.md) og [Skills hos en kunde](../del/hos-kunden.md) | Ca. 2½ time |

Tiderne er vejledende. Det er helt fint at bruge længere tid på øvelserne.

## Hvilket værktøj bruger du?

Kurset bruger to værktøjer. Du kan klare det hele med det første.

| Værktøj | Det bruger du til | Det skal du have |
| --- | --- | --- |
| **Claude-appen** (claude.ai) | Hovedværktøjet på kurset. Du uploader skills som ZIP-filer | En gratis Claude-konto med **Code execution and file creation** slået til |
| **OpenCode** | Samme skill, men læst direkte fra en mappe på din computer | OpenCode installeret. Se [OpenCode-kurset](https://hellstern.github.io/laer-opencode/start/installer/) |

## Sådan læser du siderne

!!! tip "Tip"
    Gode råd, der sparer dig tid.

!!! warning "Pas på"
    Ting, der kan gå galt, eller som har med dine data at gøre.

!!! example "Øvelse"
    Noget, du skal prøve selv.

Tekst i grå kasser er **tekst, du kan kopiere**. Klik på kopiknappen i kassens øverste højre hjørne:

```text
Hvilke skills har du adgang til lige nu? Skriv navn og én linje om hver.
```

## Din skill-mappe

Du har en mappe **Claude-skills** fra uge 1. Brug den igen. Har du den ikke, så lav den nu, f.eks. i `Dokumenter/Claude-skills`. Hver skill får sin egen undermappe.

```text
Claude-skills/
  min-marp-stil/
  faktatjek/
  ledelsesnotat/
```

Mappen er **originalen**. Claude-appen får kun en kopi, når du uploader. Ret altid i mappen, og upload igen.

## Filer til kurset

Alle filer ligger på siderne, hvor du skal bruge dem. Her er de samlet:

| Fil | Bruges i |
| --- | --- |
| [ledelsesnotat-start.zip](../filer/ledelsesnotat-start.zip) | Del 2: startskabelonen |
| [testinput-mindstrup-kommune.txt](../filer/testinput-mindstrup-kommune.txt) | Del 2, 3 og 4: testdata |
| [ledelsesnotat.zip](../filer/ledelsesnotat.zip) | Et færdigt eksempel at sammenligne med |
| [buzzword-bingo.zip](../filer/buzzword-bingo.zip) | Del 3: en skill med et script |
| [krydstabel-tjek.zip](../filer/krydstabel-tjek.zip) | Del 3: et script, der tæller rigtigt |
| [ravnsoe-medarbejdere.csv](../filer/ravnsoe-medarbejdere.csv) | Del 3: data til krydstabel-tjek |
| [faktatjek.zip](../filer/faktatjek.zip) | Del 3: skills, der arbejder sammen |
| [testark-skabelon.txt](../filer/testark-skabelon.txt) | Del 4: dit testark |

## Hvis du sidder fast

1. Kig i [Fejlfinding](../opslag/fejlfinding.md).
2. Spørg Claude: "Forklar mig i almindeligt sprog, hvorfor du ikke brugte min skill."
3. Skriv i Teams-kanalen eller ræk hånden op.
