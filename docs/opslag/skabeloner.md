# Skabeloner

Kopiér skabelonen, og udfyld felterne i `[ ]`.

## Skabelon til SKILL.md

```markdown
---
name: [navn-med-smaa-bogstaver]
description: Brug denne skill, når jeg beder om [ordene, opgaverne, til hvem]. [Hvad den laver, kort].
---

# [Titel]

Du [rolle, og hvem resultatet er til. Hvad skal læseren kunne bagefter?].

## Før du går i gang

1. [Hvad skal du finde ud af først? Hvornår skal du spørge mig?]
2. Brug kun oplysninger fra det materiale, jeg giver dig. Skriv [mangler], hvor noget mangler.

## Arbejdsgang

Kopiér tjeklisten ind i dit svar, og sæt kryds undervejs:

- [ ] 1. [Første trin]
- [ ] 2. [Andet trin]
- [ ] 3. [Tredje trin]
- [ ] 4. Gennemgå resultatet med tjekliste.md

## Format

[Resultatets faste form: overskrifter, tabel, længde, filnavn.]

## Regler

- [Regel], fordi [begrundelse].
- [Regel], fordi [begrundelse].

## Til sidst

Gennemgå resultatet med `tjekliste.md`. Ret det, der ikke er opfyldt, og gennemgå igen. Skriv til sidst, hvilke punkter der stadig ikke er opfyldt.

Se `eksempel.md` for et resultat, der lever op til reglerne. Brug formen, ikke indholdet.

---
Version 1, [dato]: første version
```

## Skabelon til tjekliste.md

```markdown
# Tjekliste til [skill'ens navn]

## Form
- [ ] [Fx: følger den faste opbygning]
- [ ] [Fx: højst én side]

## Indhold
- [ ] Alle tal og fakta findes i materialet
- [ ] [mangler] er brugt, hvor en oplysning mangler

## Det, der tit går galt
- [ ] [Den fejl, du oftest ser]
```

## Testark

Hent [testark-skabelon.txt](../filer/testark-skabelon.txt), eller kopiér den herfra.

```markdown
# Testark: [skill'ens navn]

Version, der testes: [version og dato]
Model og værktøj: [fx Claude-appen, gratis konto / OpenCode med DeepSeek V4.1 Flash Free]

## 1. Triggertest

Kør hver prompt i en ny chat.

| # | Prompt | Skal ramme? | Runde 1 | Runde 2 |
| --- | --- | --- | --- | --- |
| 1 | | Ja | | |
| 2 | | Ja | | |
| 3 | | Ja | | |
| 4 | | Ja | | |
| 5 | | Nej | | |
| 6 | | Nej | | |

Rettelser til description efter runde 1:

## 2. Testopgaver

| # | Prompt | Filer | Forventet resultat |
| --- | --- | --- | --- |
| 1 | | | |
| 2 | | | |
| 3 | | | |

## 3. Tjekpunkter og bedømmelse

### Testopgave 1

| Tjekpunkt | Uden skill | Med skill | Bevis (citat eller henvisning) |
| --- | --- | --- | --- |
| | | | |
| | | | |
| | | | |

Antal bestået: uden [ ] af [ ], med [ ] af [ ]

## 4. Med og uden: tre forskelle, der betyder noget for læseren

1.
2.
3.

Koster skill'en mere tid eller mere af brugsgrænsen?

## 5. Mine noter

Det, der ikke kan blive til et tjekpunkt, men som jeg lagde mærke til:

## 6. Rettelser og runde 2

| Rettelse | Hvorfor | Blev det bedre? |
| --- | --- | --- |
| | | |
```
