# Hodnocení praxe Evals: Lukynecek

Úloha: Komentáře na fóru (typ, skóre toxicity, akce) ([Pull Request #4](https://github.com/doudik/SPSUL_praxe_5.11/pull/4))

**Známka: 4** (54,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 3 / 15 | V odevzdání chybí opencode.json, AGENTS.md i .env.example a v README není návod, jak projekt spustit. Klíče v gitu nejsou, to je v pořádku. |
| F1 Úloha a schéma | 4,5 / 10 | README má schéma výstupu s povolenými hodnotami, ale chybí v něm popis úlohy a samostatná pravidla porovnávání. Normalizace diakritiky a velikosti písmen je v eval.js a v README jen zmíněná v části o AI asistentovi, příště pro ni přidej vlastní odstavec. |
| F2 Testovací sada | 15,5 / 20 | Sada má 15 + 10 případů, ale soubory jsou JSON pole, ne JSONL, a tezky je text místo true/false. Označené záludné případy jsou čtyři (dev 14, 15, test 9, 10), chybí aspoň jeden další a všechny texty jsou podobně krátké (83 až 161 znaků). U spamu je v datech skóre 1, ale prompt dává zřetelnému spamu 3, takže model, který se promptem řídí, vychází jako chybný: data a škálu sjednoť. |
| F3 Evaluační skript | 22 / 25 | Skript má cache, opakování při 429 i započítání nevalidního JSONu a metriky gemini-3.5-flash se surovými odpověďmi sedí. Do klíče cache přidej obsah promptu, latenci průměruj jen z úspěšných volání a chyby API počítej zvlášť od nevalidního JSONu. Surové odpovědi ukládej pro každý běh zvlášť a summary.json dej do studenti/prijmeni-jmeno/results/, jinak ho dashboard nenajde. |
| F4 Experimenty | 3 / 15 | Čtyři modely od tří poskytovatelů jsou změřené, ale jen na test sadě a jen s promptem v1. Příště změř modely nejdřív na dev, přidej prompts/v2.txt, porovnej ho s v1 a teprve nejlepší kombinace pusť na test. Výsledky dej do tabulky v README. |
| F5 Rozbor a závěr | 11,5 / 15 | Výpočet ceny z naměřených tokenů sedí a rozbor vysvětluje, proč se model spletl, jen chyba 3 je test id 6, ne dev. Bez běhu na dev nejde rozdíl dev a test změřit a neplatný JSON u gemini-3.5-flash v raw_responses.json není: všech 7 odpovědí je validních a případy 1, 2 a 9 chybí, protože selhalo volání API. U AI asistenta uveď konkrétní modely a kdy došlo k přepnutí. |
| Srážka: Změny mimo vlastní složku | -5 | Soubory jsou v kořeni repa (eval.js, data/, prompts/, results/, package.json), upraven kořenový README.md, studenti/prijmeni-jmeno je prázdný soubor, ne složka. |

## Zpětná vazba

eval.js umí cache přes sha256, čekání při 429 a normalizaci při porovnání a čtyři změřené modely od tří poskytovatelů dávají srovnání. Chybí ale většina Fáze 0, prompt v2 a běhy na dev a práce leží v kořeni repozitáře místo ve složce studenti/prijmeni-jmeno.

### Co se povedlo

- eval.js: cache přes sha256, čekání 15 s při 429, nevalidní JSON se započítá a neshodí běh.
- results/summary.json má správný formát a čtyři běhy od tří poskytovatelů (groq, gemini, mistral), čísla posledního běhu sedí se surovými odpověďmi.
- Výpočet ceny v README (574 a 202 tokenů na dotaz, 0,489 USD za 10 000 dotazů) vychází z naměřených tokenů a sedí.
- Rozbor chyb u dev 14 a test 3 vysvětluje, proč se model spletl, včetně přiznání nejasné hranice v zadání.

### Co příště zlepšit

- Pracuj jen ve složce studenti/prijmeni-jmeno/ a přidej do ní opencode.json, AGENTS.md, .env.example a návod ke spuštění v README.
- Doplň do README popis úlohy a konkrétní pravidla porovnávání (normalizace diakritiky, velikost písmen, skóre jako řetězec).
- Ulož data/dev.jsonl a data/test.jsonl jako skutečné JSONL, tezky jako true/false a přidej aspoň jeden další záludný případ. Skóre spamu v datech a škálu v promptu sjednoť.
- Měř tři modely nejdřív na dev s v1, napiš prompts/v2.txt a teprve potom pusť test. Výsledky dej do tabulky v README.
- Ukládej surové odpovědi pro každý běh zvlášť, aby šla zpětně ověřit všechna čísla, a do klíče cache dej obsah promptu.
- Chyby API počítej zvlášť od nevalidního JSONu a latenci průměruj jen z úspěšných volání: u gemini-3.5-flash je v summary 5,19 s, z odpovědí, které přišly, vychází asi 7,4 s.
