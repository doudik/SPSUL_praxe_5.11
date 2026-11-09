# Hodnocení praxe Evals: koritkek

Úloha: Zprávy o počasí ([Pull Request #9](https://github.com/doudik/SPSUL_praxe_5.11/pull/9))

**Známka: 1** (99 bodů ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 15 / 15 | AGENTS.md, .env.example a návod ke spuštění jsou v pořádku a klíče v repozitáři nejsou. opencode.json s Devstralem je připravený, příště ho i vyzkoušej a do README napiš, jak to dopadlo. |
| F1 Úloha a schéma | 10 / 10 | Schéma i pravidla jsou konkrétní. Zvlášť dobře je rozhodnuté, že u rozpětí teplot se bere nejvyšší hodnota a že jiný pád města je chyba. |
| F2 Testovací sada | 17 / 20 | Správné odpovědi sedí, včetně °F v #19 a ironie v #11. Pro gpt-oss je sada s promptem v2 moc lehká (100 % na dev i test). Příště přidej delší zprávy, teď je medián 10 slov, a víc případů, kde se model opravdu rozhoduje. |
| F3 Evaluační skript | 25 / 25 | Skript je úplný a ošetřuje výpadky sítě, 429 i nevalidní JSON. Přepočet ze surových odpovědí sedí na summary.json. |
| F4 Experimenty | 15 / 15 | Porovnání v1 a v2 je přehledné a README vysvětluje, proč jsou všechny tři modely od Groqu. Chybí ale srovnání modelů od druhého poskytovatele, takže je nejde zobecnit. |
| F5 Rozbor a závěr | 14 / 15 | Rozbor chyb je poctivý, hlavně že přiznáváš, že většina chyb v1 byla v nejasném zadání, ne v modelu. V sekci AI asistent chybí konkrétní model, přepínání a srovnání menšího a většího modelu, příště si to vyzkoušej v OpenCode aspoň na jedné malé úloze. |
| Bonus: Vlastní dashboard | +3 | |

## Zpětná vazba

Odevzdání je technicky pečlivé: skript počítá metriky správně, čísla v tabulce README sedí na results/ a rozbor chyb vysvětluje, proč se model spletl. Hlavní slabinou je sada, na které oba gpt-oss s promptem v2 dosáhly 100 % na dev i test.

### Co se povedlo

- src/eval.py ošetřuje 429, výpadek sítě i nevalidní JSON (allam-2-7b v2 má 93 % validních a běh nespadl).
- Schéma a pravidla porovnávání v README jsou konkrétní, například nejvyšší hodnota u rozpětí teplot a jiný pád města jako chyba.
- Rozbor chyb u dev #8, #11 a #14 rozlišuje chybu modelu a nejasné zadání a ukazuje, že v2 pomohlo díky konkrétním pravidlům.
- Cena 10 000 dotazů pro gpt-oss-20b v2 (0,35 USD) vychází z naměřených tokenů a po přepočtu sedí.

### Co příště zlepšit

- Udělej testovací sadu těžší a pestřejší: skoro polovina vět (12 z 25) má tvar 'Město: počasí, teplota' a medián délky je 10 slov. Přidej delší zprávy, víc ironie a dvojznačných textů, aby rozdíly zůstaly i u silných modelů.
- Do sekce AI asistent doplň konkrétní model, kdy a proč se přepínalo a jaký rozdíl byl mezi menším a větším modelem.
- Přidej aspoň jeden model od jiného poskytovatele, aby šlo srovnání zobecnit mimo Groq.
- Dvě věty v README neodpovídají tabulce: 'každý model 2 chyby z 15' a v reflexi 'malé modely zvládnou většinu případů'. Pro allam-2-7b neplatí (13 %, s v2 40 %), příště text zkontroluj proti konečným výsledkům.
- Záludnosti °F, krupobití a text mimo počasí jsou jen v test sadě. Příště je dej i do dev sady, aby pravidla v promptu vznikala z chyb, které na dev uvidíš.
