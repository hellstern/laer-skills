# Felter i SKILL.md

Til de fleste skills har du kun brug for `name` og `description`. Holder du dig til dem, virker skill'en alle steder. Resten er til særlige behov.

## De fælles felter

Felterne kommer fra den åbne standard Agent Skills.

| Felt | Betydning | Claude-appen | OpenCode | Claude Code |
| --- | --- | --- | --- | --- |
| `name` | Skill'ens navn. Små bogstaver, tal og bindestreg, højst 64 tegn | Påkrævet | Valgfri. Mappens navn er id | Valgfri. Standard er mappens navn |
| `description` | Hvad skill'en gør, og hvornår den skal bruges | Påkrævet. Hjælpesiden nævner højst 200 tegn | Uden den er skill'en usynlig for agenten | Anbefalet. Afkortes ved 1.536 tegn |
| `license` | Licens, hvis du deler skill'en offentligt | Tilladt | Tilladt, bruges ikke | Tilladt, bruges ikke |
| `compatibility` | Hvilke værktøjer skill'en er lavet til | Tilladt | Tilladt, bruges ikke | Tilladt, bruges ikke |
| `metadata` | Frie oplysninger, f.eks. version eller forfatter | Tilladt | Bruges til `opencode/autoinvoke` | Tilladt, til dit eget brug |
| `allowed-tools` | Værktøjer, der må bruges uden at spørge, mens skill'en kører | Tilladt | Nej. Bruger rettigheder i `opencode.json` | Ja |

!!! warning "Claude-appen afviser ukendte felter"
    Uploader du en skill i Claude-appen med et felt, den ikke kender, f.eks. `disable-model-invocation`, får du en fejl. Claude Code og OpenCode ignorerer derimod felter, de ikke kender. Skal skill'en virke alle steder, så brug kun felterne i tabellen ovenfor.

## Felter kun til OpenCode

| Felt | Betydning |
| --- | --- |
| `disable-model-invocation: true` | Agenten kan ikke selv vælge skill'en. Du henter den med `@navn` |
| `metadata:` med `opencode/autoinvoke: false` | Samme virkning. Vinder, hvis begge er sat |

Rettigheder sætter du i `opencode.json` med handlingen `skill`: `allow`, `ask` eller `deny`. Se [opencode.ai/docs/skills](https://opencode.ai/docs/skills/).

## Felter kun til Claude Code

Claude Code har flest felter. De vigtigste:

| Felt | Betydning |
| --- | --- |
| `when_to_use` | Ekstra tekst om, hvornår skill'en skal bruges. Lægges til description |
| `disable-model-invocation: true` | Claude kan ikke selv vælge skill'en. Du starter den med `/navn`. God til skills, der gør noget, f.eks. sender eller udgiver |
| `user-invocable: false` | Skjuler skill'en i `/`-menuen, så kun Claude bruger den. God til baggrundsviden |
| `argument-hint` | Vises som hjælp, når du skriver `/navn` |
| `paths` | Skill'en bruges kun, når der arbejdes med filer, der passer til mønstret |
| `context: fork` | Skill'en kører i en hjælpeagent, der ikke kan se samtalen |
| `model`, `effort` | Vælger model og indsats, mens skill'en kører |

I Claude Code kan instruktionerne også bruge `$ARGUMENTS`, som bliver erstattet af det, du skriver efter `/navn`. Se [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) for den fulde liste.

## Eksempel: en skill, der virker alle steder

```markdown
---
name: moedereferat
description: Brug denne skill, når jeg beder om et referat af et møde ud fra noter eller en transskription. Skriver beslutninger, ansvarlige og frister i en fast tabel.
metadata:
  version: "1.0"
  forfatter: Anna
---

# Mødereferat
...
```
