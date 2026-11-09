# Hodnocení praxe Evals: VilemMaly

Úloha: Hlášení závad v učebně ([Pull Request #8](https://github.com/doudik/SPSUL_praxe_5.11/pull/8))

**Známka: 1** (98,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 15 / 15 | Konfigurace asistenta, AGENTS.md i .env.example jsou v pořádku a klíče v historii nejsou. README říká, jak projekt spustit. |
| F1 Úloha a schéma | 9,5 / 10 | Schéma a pravidla porovnávání jsou konkrétní. Pravidlo o řetězci 'null' ale skript nedodržuje, v compare_field se 'null' a prázdný řetězec berou jako správné null. |
| F2 Testovací sada | 19 / 20 | Záludné případy jako 'patnáct set', ironie nebo kabinet vedle učebny jsou dobře vymyšlené. Definice priorit v README se u závady jednoho zařízení překrývají (dev id 2 je 'stredni', test id 25 'vysoka'), ujasni si, kam taková závada patří. Hlášení jsou si délkou i tématem dost podobná. |
| F3 Evaluační skript | 25 / 25 | Skript pokrývá všechno ze zadání a čísla v results/ odpovídají surovým odpovědím. Opakují se jen chyby 429 a 5xx, timeout (např. u Gemmy v dev id 2) ne, příště přidej jeden retry. Klíč mezipaměti počítá s názvem promptu, ne s jeho textem, takže po úpravě v2.txt by se vracely staré odpovědi. |
| F4 Experimenty | 14 / 15 | Čtyři modely u dvou poskytovatelů a tabulka přesně podle summary.json jsou v pořádku. V README chybí závěr, že v2 uškodilo gpt-oss-20b (test 90 % na 70 %), to je zajímavý poznatek. |
| F5 Rozbor a závěr | 11,5 / 15 | Rozbory mají vstup, výstup i příčinu. Cena v doporučení vychází z jiných modelů, než je doporučený Qwen, příště najdi cenu právě tohoto modelu. V části o asistentovi chybí, co konkrétně a s jakým modelem se dělo. |
| Bonus: Konzistence | +3 | |
| Bonus: Vlastní dashboard | +1,5 | |

## Zpětná vazba

V odevzdání je funkční eval skript, čtyři modely u dvou poskytovatelů a čísla v README přesně odpovídají results/. Největší prostor ke zlepšení je v definicích priorit, které se překrývají, a v závěrech z porovnání promptů.

### Co se povedlo

- src/eval.py: cache, retry při 429, parsování JSONu a ukládání surových odpovědí fungují a výsledky v results/ jdou zpětně přepočítat.
- Záludné případy v dev.jsonl (id 8 'patnáct set', id 9 ironie, id 14 kabinet vedle učebny) jsou opravdu záludné.
- Bonus konzistence: consistency_results.json ukazuje, že u id 4 se priorita při temperature 1 mění mezi třemi hodnotami.
- Rozbor chyby id 6 (modrá obrazovka) vysvětluje, proč model zvolil jinou prioritu než definice.

### Co příště zlepšit

- Definice priorit v README se překrývají: 'vysoka' zahrnuje nepoužitelné zařízení, 'stredni' závadu, která se netýká celé učebny. Jeden rozbitý počítač proto vychází jednou 'stredni' (dev id 2) a jednou 'vysoka' (test id 25). Doplň do definice, kam patří závada jednoho zařízení.
- V README dopiš závěr z porovnání v1 a v2: u gpt-oss-20b prompt v2 snížil úplnou shodu (dev z 86,7 % na 80 %, test z 90 % na 70 %), u Qwenu na dev pomohl (z 86,7 % na 93,3 %).
- Pravidlo o řetězci 'null' v README a compare_field v eval.py si odporují, uprav jedno z nich.
- V doporučení použij cenu právě doporučeného modelu a v části o AI asistentovi napiš, který model co řešil a kde selhal.
- Commity dělej průběžně po každé fázi, ať je v historii vidět postup práce.
