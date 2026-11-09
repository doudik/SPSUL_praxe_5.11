# Hodnocení praxe Evals: proky24

Úloha: Inzeráty aut ([Pull Request #3](https://github.com/doudik/SPSUL_praxe_5.11/pull/3))

**Známka: 1** (96,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 15 / 15 | Konfigurace i `AGENTS.md` jsou použitelné a klíče v repozitáři nejsou. Do návodu ke spuštění ještě přidej vytvoření `.env` podle `.env.example`, bez něj skript skončí chybou o chybějícím klíči. |
| F1 Úloha a schéma | 9 / 10 | Schéma i pravidla porovnávání jsou konkrétní a zahrnují i hraniční zápisy jako `220k` nebo `150.000 km`. PR příště otevři jako Draft, aby bylo vidět, že práce běží. |
| F2 Testovací sada | 19 / 20 | Záludné případy jako id 1 (číslovky slovy), id 8 („Bávo“ a model na konci věty) a id 24 (pračka) opravdu něco měří a správné odpovědi sedí. Většina ostatních vět má stejnou stavbu, příště přidej jiné pořadí údajů, inzerát jen ze zkratek a případ mimo kategorii i do dev sady (pračka je jen v test sadě). |
| F3 Evaluační skript | 24,5 / 25 | Skript je úplný a odpovědi v `results/` odpovídají číslům v `summary.json`. Cache klíč počítej i z obsahu promptu, jinak po úpravě `v2.txt` dostaneš staré odpovědi. |
| F4 Experimenty | 14,5 / 15 | Srovnání v1 a v2 na třech modelech je čitelné a oprava případu 8 je vidět i v surových odpovědích. Do tabulky v README patří i běhy `gemini-3.5-flash` a `gemma-4-31b-it` ze `summary.json`: `gemini-3.5-flash` s `v1` má na dev 100 %, takže `gpt-oss-120b` s 93,3 % není druhá nejlepší kombinace. |
| F5 Rozbor a závěr | 14,5 / 15 | Rozbor chyb jde k příčině a u případu 18 přiznává možnou chybu ve vlastní správné odpovědi, což je správný postup. Výpočet ceny z naměřených tokenů sedí. Oprav tvrzení, že `gpt-oss-120b` chyby s čísly slovy nedělá: s `v2` vrátil u případu 1 nájezd 200000 místo 250000. U rozdílu dev a test uveď, že pokles na test je jediný případ 18 a jeden případ z deseti znamená 10 procentních bodů. |

## Zpětná vazba

Odevzdání je kompletní od konfigurace po rozbor chyb a čísla v README sedí na `results/summary.json`. Nejsilnější je rozbor případu 18, kde otevřeně uvádíš, že problém je v pravidlech porovnávání, ne v modelu.

### Co se povedlo

- Záludné případy v `data/dev.jsonl` měří to, co mají: id 1 (číslovky slovy) a id 10 („Francouze“) oddělily `gpt-oss-20b` od `gpt-oss-120b` a `gemini-3.5-flash-lite`, id 8 („Bávo“ a model na konci věty) s `v1` neprošel u žádného ze tří modelů v tabulce.
- S `prompts/v2.txt` prošel id 8 u všech tří modelů a `gemini-3.5-flash-lite` má na dev 100 %.
- Finální měření na test sadě proběhlo na dvou kombinacích a rozbor id 18 správně odlišuje chybu modelu od nejednoznačné správné odpovědi.
- Výpočet ceny z naměřených tokenů (887 vstupních a 55 výstupních na dotaz, zhruba 4 $ denně) je správně.

### Co příště zlepšit

- Většina vět v sadě má stejnou stavbu „Prodám X, rok, najeto, cena“. Přidej jiné pořadí údajů, inzeráty jen ze zkratek a delší text, ze kterého se údaje musí vybrat.
- Klíč cache počítej i z obsahu promptu, ne jen z jeho názvu.
- V README doplň vytvoření `.env` podle `.env.example` a do tabulky přidej běhy `gemini-3.5-flash` a `gemma-4-31b-it`. Podle nich uprav, která kombinace je druhá nejlepší.
- Oprav v README větu, že `gpt-oss-120b` chyby s čísly slovy nedělá (u id 1 s `v2` vrátil 200000) a že je desetinásobně větší: 120 proti 20 miliardám je šestinásobek.
- PR otevírej jako Draft hned při výběru úlohy.
