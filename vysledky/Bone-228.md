# Hodnocení praxe Evals: Bone-228

Úloha: SMS zprávy: phishing a typ podvodu ([Pull Request #6](https://github.com/doudik/SPSUL_praxe_5.11/pull/6))

**Známka: 2** (80,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 15 / 15 | Všech pět částí F0 je v pořádku, klíče zůstaly mimo git a .env.example sedí s názvy v src/eval.py. |
| F1 Úloha a schéma | 9 / 10 | Schéma i pravidla porovnávání jsou konkrétní a kód je opravdu dodržuje (normalize v src/eval.py). PR nebyl otevřený jako Draft, příště použij Create draft pull request. |
| F2 Testovací sada | 16 / 20 | Správné odpovědi sedí a legitimní zprávy o zásilce a bance (test 9, 10) opravdu zkoušejí, jestli se model nenechá nachytat. V 19 z 20 podvodných SMS je ale odkaz a v žádné legitimní není, takže model může rozhodovat jen podle odkazu. Příště přidej legitimní SMS s odkazem, podvod bez odkazu, překlepy, zprávu bez diakritiky a případ typu jine. |
| F3 Evaluační skript | 24,5 / 25 | Skript je kompletní a odolný: má cache, při 429 čeká podle Retry-After a zvládá i JSON v bloku ```json. V src/eval.py je ale poškozená čeština (ÄekÃ¡m), a to i ve výchozí hodnotě pole uloha pro summary.json, takže ty řetězce oprav a hlídej kódování při ukládání. |
| F4 Experimenty | 8 / 15 | Tři modely na dev s v1 a tabulka s čísly, která sedí s results/summary.json, v odevzdání jsou. V prompts/v2.txt je cílená úprava na podvod bez odkazu, chybí ale její běh na dev a měření na test sadě, takže příště si na ně nech rezervu v limitu. |
| F5 Rozbor a závěr | 8 / 15 | Tokeny pro 10 000 SMS vycházejí z naměřených hodnot a násobení je správně, cena ale patří modelu command-r7b, ne doporučenému north-mini-code, a v doporučení chybí prompt. V rozboru chyb uveď i u Liquidu text SMS a přesnou odpověď modelu a u AI asistenta napiš všechny použité nástroje, konkrétní modely a kde selhaly. |

## Zpětná vazba

Skript, mezipaměť a opakování při 429 jsou v odevzdání hotové a všechna čísla v README sedí s results/summary.json i se surovými odpověďmi. Nejvíc chybí běh v2 a měření na test sadě.

### Co se povedlo

- src/eval.py zvládá 429 s Retry-After, JSON v bloku ```json i chybu API bez pádu, dva neodpovězené případy u Liquidu se správně započítaly jako nevalidní.
- Odhad 3 713 333 vstupních a 1 410 000 výstupních tokenů pro 10 000 SMS vychází z naměřených hodnot běhu Cohere a násobení v README je správně.
- README otevřeně popisuje, proč chybí Gemini, Groq a test sada, a výsledek Liquidu označuje jako neúplný.
- prompts/v2.txt reaguje na konkrétní chybu z dev 9: výslovně říká, že podvod může být i bez odkazu, a oba few-shot příklady jsou mimo test sadu.

### Co příště zlepšit

- Spusť prompts/v2.txt na dev hned po napsání a porovnej ho s v1. Asistenta nech na jiném poskytovateli než eval: opencode.json i všechny tři běhy jedou přes OpenRouter, který má dohromady jen 50 požadavků denně.
- Uprav sadu tak, aby nešlo rozhodovat jen podle odkazu: přidej legitimní SMS s odkazem, podvod bez odkazu, případ typu jine, překlepy, ironii a delší hovorový text.
- U doporučení vezmi cenu placené varianty modelu, který opravdu doporučuješ, a napiš i prompt. Když placená varianta neexistuje, doporuč měřený model, u kterého cena je.
- V rozboru chyb uveď u každé položky text SMS a přesnou odpověď modelu a u dev 9 zvaž, jestli správná odpověď není sporná. U AI asistenta vypiš všechny použité nástroje, konkrétní modely a kde selhaly.
