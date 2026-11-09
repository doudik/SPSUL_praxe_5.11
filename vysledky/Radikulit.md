# Hodnocení praxe Evals: Radikulit

Úloha: Jídelníček: název jídla, kategorie, alergeny ([Pull Request #7](https://github.com/doudik/SPSUL_praxe_5.11/pull/7))

**Známka: 3** (63,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 9 / 15 | AGENTS.md v odevzdání chybí a README neříká, jak skript nainstalovat a spustit. Příště přidej příkaz typu `pip install ...` a `python eval.py`. |
| F1 Úloha a schéma | 9 / 10 | Schéma a pravidla porovnávání jsou konkrétní, alergeny se porovnávají jako množina. Schéma počítá s 'jine' a null, prompt v1 je ale neuvádí, příště je tam doplň a PR otevři jako Draft. |
| F2 Testovací sada | 17 / 20 | Většina vstupů je krátká (16 z 25 pod 60 znaků) a některá jídla se opakují, přidej delší texty a případy s chybějícím údajem nebo mimo kategorie. U názvů si urči jedno pravidlo: v dev 5 a dev 10 přílohy vypadávají, v test 3 a 4 se do názvu přepisují. V dev 11 je navíc 'bramborová' kaše, která ve vstupu není. |
| F3 Evaluační skript | 21,5 / 25 | Skript umí cache, 429 i nevalidní JSON a summary.json má správný formát. Příště ulož surové odpovědi do results/, běhy do summary.json přidávej místo přepisování a model se sadou ber z parametrů příkazové řádky. |
| F4 Experimenty | 1 / 15 | Z Fáze 4 je tu jeden běh v1 na dev s jedním modelem, druhý model, v2, test sada ani tabulka chybí. Příště měř hned po prvním běhu aspoň další model. |
| F5 Rozbor a závěr | 6 / 15 | U rozboru uváděj jen chyby, které jsou vidět ve výstupu, a ulož surové odpovědi, aby šly ověřit. Cenu počítej pro model, který byl změřen. Reflexe má 4 věty, zadání chce 5 až 10. |

## Zpětná vazba

V odevzdání je skript s cache, opakováním při 429 a správně formátovaným summary.json, který změřil jeden běh v1 na dev. Srovnání modelů, v2 a test sada chybí, Fáze 5 je proto hotová jen zčásti.

### Co se povedlo

- eval.py: cache podle modelu, verze promptu a vstupu, pauza při 429 a nevalidní JSON nespadne, jen se započítá.
- README: pravidla porovnávání jsou konkrétní, například alergeny jako množina bez ohledu na pořadí.
- V sadách jsou záludné případy, třeba dev 6 s ironií a opravou, dev 14 se dvěma jídly nebo test 6 s překlepy.
- V rozboru chyby u dev 11 je přiznaná vada ve vlastní správné odpovědi, přesně takový rozbor zadání chce.

### Co příště zlepšit

- Přidej AGENTS.md a do README návod ke spuštění (instalace, příkaz).
- Změř aspoň 3 modely a napiš prompts/v2.txt, jinak nemáš co porovnat. Ukládej surové odpovědi do results/.
- Správné názvy piš podle jednoho pravidla: v dev 5 a dev 10 přílohy vypadávají, v test 3 a 4 se do názvu přepisují. V dev 11 je navíc 'bramborová' kaše, která ve vstupu není. Pravidlo napiš i do promptu, jinak model ztrácí body zbytečně.
- V rozboru chyb uváděj jen chyby doložené surovými odpověďmi. Chyby 1 a 2 odporují tvému summary.json (alergeny 1.0, validní JSON 1.0).
