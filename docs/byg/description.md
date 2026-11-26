# Skriv en god description

Description afgør, om din skill bliver brugt. Claude ser kun navn og description, når den vælger, så den skal kunne stå alene.

## Hvad en god description indeholder

1. **Hvornår** skill'en skal bruges, med de ord, du og dine kolleger faktisk skriver
2. **Hvad** den laver: hvilken slags resultat kommer der ud
3. **Hvem** det er til, hvis det gør en forskel

En opskrift, der virker:

```text
Brug denne skill, når jeg beder om [ordene, opgaverne, til hvem]. [Hvad den laver, kort].
```

## Svag og stærk

| Svag | Hvorfor | Stærk |
| --- | --- | --- |
| `Hjælper med notater.` | For bred, og den siger ikke, hvornår. Er et mødereferat eller en indkøbsliste også et notat? | `Brug denne skill, når jeg beder om et ledelsesnotat, et beslutningsoplæg eller en kort status til en direktion ud fra data eller mine noter. Skriver højst én side i fire faste afsnit.` |
| `Ledelsesnotat efter Azantas skabelon v3 med RACI-matrix.` | Bruger ord, som ingen skriver i en opgave | `Brug denne skill, når jeg beder om et notat til ledelsen eller et beslutningsoplæg. ...` |
| `Brug ALTID denne skill.` | Bliver brugt til alt, også det, den ikke passer til | Beskriv de opgaver, den passer til |

## Fem gode vaner

- **Det vigtigste først.** Værktøjerne kan afkorte lange descriptions. Start med det, der afgør valget.
- **Brug dine egne ord.** Skriver du "notat til ledelsen", så skal det stå i description, ikke kun "ledelsesnotat".
- **Tag synonymer med.** Ledelsesnotat, beslutningsoplæg, status til direktionen.
- **Sig, hvad der kommer ud.** "Skriver højst én side i fire faste afsnit."
- **Hold den kort.** Claude-appens hjælpeside nævner højst 200 tegn. Får du en fejl ved upload, så kort den ned. Den åbne standard tillader op til 1.024 tegn.

!!! tip "For bred eller for smal?"
    Er description for bred, bliver skill'en brugt til opgaver, den ikke passer til. Er den for smal, bliver den ikke brugt, når du formulerer dig lidt anderledes. Du finder balancen ved at teste, se [Bliver den brugt?](../test/triggertest.md).

!!! example "Øvelse: skriv din description"
    Åbn `ledelsesnotat/SKILL.md` fra startskabelonen. Øverst står:

    ```text
    description: Brug denne skill, når jeg beder om [skriv, hvornår Claude skal bruge den: hvilke ord, hvilke opgaver, til hvem]. Skriver [skriv kort, hvad den laver].
    ```

    1. Skriv tre måder, du selv ville bede om et ledelsesnotat på. Hvilke ord går igen?
    2. Udfyld felterne i `[ ]`, så de ord står i description.
    3. Tæl tegnene. Er den over 200, så kort den ned. Det vigtigste skal stå først.

??? success "Et bud"
    ```text
    description: Brug denne skill, når jeg beder om et ledelsesnotat, et beslutningsoplæg eller en kort status til ledelsen ud fra data. Skriver én side i fire faste afsnit.
    ```

    156 tegn. Din kan godt være anderledes. Det vigtige er, at dine egne ord står i den.

!!! example "Tjekliste"
    - [ ] Min description siger både hvornår og hvad
    - [ ] Den bruger de ord, jeg selv skriver
    - [ ] Det vigtigste står først
    - [ ] Den er under 200 tegn
