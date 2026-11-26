# 4. Test og evaluering

Du har prøvet din skill og set, at den virker. Men virker den hver gang? På andre formuleringer? På svære input? Og er den overhovedet bedre end ingen skill? I denne del lærer du at teste en skill systematisk, ligesom man tester et produkt. Det tager cirka 1¼ time.

Metoden bygger på den åbne standard [Agent Skills](https://agentskills.io/skill-creation/evaluating-skills), men er gjort enkel nok til at klare med et testark og en ny chat.

| Side | Du lærer | Tid |
| --- | --- | --- |
| [Bliver den brugt?](triggertest.md) | At teste description med prompts, der skal og ikke skal ramme | 20 min |
| [Med og uden skill](med-og-uden.md) | At sammenligne med en baseline | 20 min |
| [Testsæt og tjekpunkter](testsaet.md) | At skrive testopgaver, tjekpunkter og bedømme med bevis | 25 min |
| [Forbedringsløkken](forbedring.md) | At rette, teste igen og vide, hvornår du er færdig | 15 min |

Hent [testark-skabelon.txt](../filer/testark-skabelon.txt). Du udfylder det undervejs og gemmer det sammen med din skill.

!!! abstract "To spørgsmål, to slags test"
    | Spørgsmål | Test | Side |
    | --- | --- | --- |
    | Bliver skill'en brugt på de rigtige opgaver? | Triggertest | [Bliver den brugt?](triggertest.md) |
    | Bliver resultatet bedre med skill'en? | Kvalitetstest med og uden | [Med og uden skill](med-og-uden.md) og [Testsæt og tjekpunkter](testsaet.md) |

Når du er færdig med del 4, kan du:

- [ ] Lave en triggertest med prompts, der skal og ikke skal ramme
- [ ] Køre den samme opgave med og uden skill og sammenligne
- [ ] Skrive tjekpunkter, der kan bedømmes objektivt
- [ ] Bedømme et resultat med bevis, ikke med mavefornemmelse
- [ ] Rette skill'en ud fra testen og vide, hvornår du kan stoppe
