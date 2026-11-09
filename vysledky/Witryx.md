# Hodnocení praxe Evals: Witryx

Úloha: Objednávky v pizzerii ([Pull Request #1](https://github.com/doudik/SPSUL_praxe_5.11/pull/1))

**Známka: 1** (93,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 14 / 15 | Do AGENTS.md přidej příkaz ke spuštění evalu, asistent ho pak nemusí hledat. K modelu GPT-6.1 Terra dopiš do README, přes jaký účet běží a jestli je zdarma. |
| F1 Úloha a schéma | 9,5 / 10 | Schéma a pravidla jsou konkrétní. Chybí pravidlo pro „Margherita“ bez počtu: 1, nebo null? Takové hranice je potřeba rozhodnout před psaním správných odpovědí. |
| F2 Testovací sada | 16,5 / 20 | Záludné případy jsou dobře vymyšlené. Texty jsou ale krátké a adresy jen ze dvou měst, přidej dlouhý rozvláčný text, překlep, ironii a počet v jiném formátu, třeba „tucet“. U referencí hlídej konzistenci: dev 4 má počet null, dev 8 a test 18 mají u stejného typu vstupu 1. |
| F3 Evaluační skript | 25 / 25 | Skript je důkladný: cache, Retry-After, kontrola kvóty OpenRouteru a režim --cache-only na přepočet po opravě referencí. Do řádků run-*.jsonl příště ukládej i název promptu, jinak se běhy v1 a v2 dají rozlišit jen nepřímo. |
| F4 Experimenty | 15 / 15 | Tabulka pokrývá všech šest běhů včetně tokenů a latence. Na dev měl Nemotron stejnou úplnou shodu jako GPT-OSS 20B, takže by na testu víc řeklo srovnání s ním než druhý prompt na stejném modelu. |
| F5 Rozbor a závěr | 13,5 / 15 | Rozbor odděluje fakta od hypotéz a rozlišuje chybu modelu, nejasné pravidlo a chybu reference, výpočet ceny vychází správně. V doporučení chybí, proč vítězí GPT-OSS 20B a ne Nemotron se stejnou shodou na dev. U asistenta doplň konkrétní selhání a rozdíl mezi menším a větším modelem. |

## Zpětná vazba

Odevzdání je úplné, čísla v README odpovídají souboru results/summary.json a skript je pečlivý. Největší slabina je testovací sada: texty jsou krátké, počty bez číslovky nejsou v referencích řešené stejně a v případu 25 chybí položka.

### Co se povedlo

- src/eval.js má cache podle poskytovatele, modelu, promptu i vstupu, čekání podle Retry-After a režim --cache-only, kterým šly po opravě dev 5 přepočítat výsledky bez volání API.
- Záludné případy 11 až 14 a 22 až 25 pokrývají negaci, osobní odběr s jinou adresou, dotaz bez objednávky a neznámý počet.
- Tabulka v README obsahuje všech šest běhů i s tokeny a latencí a odpovídá summary.json, cena 1,13355 USD se z tokenů dá přepočítat.
- V README jsou poctivě uvedené nedokončené běhy Gemini a Gemmy kvůli 429 i chyba s textem „null“ v dev 5.

### Co příště zlepšit

- Před psaním referencí rozhodni, co znamená „Margherita“ bez počtu: dev 4 má null, dev 8 a test 18 mají 1 a modely v dokončených bězích vrací null.
- V testovacím případu 25 chybí položka hawai s null, i když je objednaná (srovnej s dev 14). Když se model s referencí neshodne, zkontroluj nejdřív referenci a porovnej ji s podobnými případy.
- Přidej delší rozvláčné texty, překlep, ironii a počet v jiném formátu, ať se případy liší víc než jen počty a městy.
- U asistenta popiš konkrétní selhání a rozdíl mezi menším a větším modelem. Do doporučení patří i srovnání s ostatními změřenými modely, nejen v1 proti v2.
