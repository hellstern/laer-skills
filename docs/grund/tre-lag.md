# Claude læser i tre lag

Du kan have mange skills slået til på én gang, uden at Claude bliver langsommere eller glemmer din opgave. Det skyldes, at Claude ikke læser alle dine skills hele tiden. Den læser dem i tre lag.

| Lag | Hvad | Hvornår | Hvor meget |
| --- | --- | --- | --- |
| **1** | `name` og `description` | Altid, for alle dine skills | Ca. 100 tokens pr. skill |
| **2** | Resten af SKILL.md | Når opgaven passer til description | Hold det kort, højst ca. 500 linjer |
| **3** | Ekstra filer og scripts | Kun når SKILL.md siger, at de skal bruges | Praktisk talt ubegrænset |

Det kaldes på engelsk *progressive disclosure*: Claude får lidt at vide først og mere, når der er brug for det.

## Hvad betyder det for dig?

**Description er det vigtigste, du skriver.** Claude ser kun navn og description, når den skal beslutte, om skill'en passer. Rammer description ikke, bliver resten af skill'en aldrig læst, uanset hvor god den er.

**Det lange skal ligge i lag 3.** Eksempler, skabeloner, ordlister og lange regler lægger du i ekstra filer. Så fylder de kun, når de bruges.

**SKILL.md skal sige, hvornår en fil skal læses.** Claude åbner ikke ekstra filer af sig selv. Står der ikke "Gennemgå notatet med `tjekliste.md`", bliver tjeklisten ikke brugt.

## Sådan ser det ud i praksis

Du har tre skills slået til: `min-marp-stil`, `faktatjek` og `ledelsesnotat`. Du skriver:

```text
Skriv et ledelsesnotat til direktøren ud fra disse tal.
```

1. **Lag 1:** Claude kigger på de tre descriptions. Kun `ledelsesnotat` passer.
2. **Lag 2:** Claude læser hele `ledelsesnotat/SKILL.md`.
3. **Lag 3:** SKILL.md siger "Se `eksempel.md`" og "Gennemgå notatet med `tjekliste.md`". Claude åbner de to filer, når den når til de trin.

De to andre skills fylder kun deres ene linje med description.

!!! tip "Kan jeg se, om skill'en blev brugt?"
    I Claude-appen kan du ofte se i svaret, at Claude åbner en skill, f.eks. en linje om, at den læser `SKILL.md`. Kan du ikke se det, så spørg bagefter: "Hvilken skill brugte du, og hvilke filer i den læste du?"

!!! example "Øvelse: gæt, hvad Claude læser"
    Se på de tre opgaver. Hvilken skill bliver brugt, og hvilke filer læser Claude? Du har de samme tre skills slået til som ovenfor.

    1. "Lav 5 slides om vores nye kursus."
    2. "Tjek tallene i mit notat mod regnearket."
    3. "Hvad er hovedstaden i Norge?"

??? success "Facit"
    1. `min-marp-stil`. Claude læser dens SKILL.md og de filer, den henviser til.
    2. `faktatjek`. Måske også `ledelsesnotat`, hvis notatet skal rettes bagefter, men "tjek tallene" passer bedst på faktatjek.
    3. Ingen. Ingen description passer, så ingen SKILL.md bliver læst.

!!! example "Tjekliste"
    - [ ] Jeg kan forklare de tre lag
    - [ ] Jeg ved, hvorfor description er det vigtigste
    - [ ] Jeg ved, at SKILL.md skal henvise til de ekstra filer
