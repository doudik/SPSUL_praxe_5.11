# Hodnocení praxe Evals: JirikCZ69

Úloha: Inzeráty bytů ([Pull Request #5](https://github.com/doudik/SPSUL_praxe_5.11/pull/5))

**Známka: 1** (90,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 14,5 / 15 | AGENTS.md uvádí requests a python-dotenv, ale src/eval.py používá jen standardní knihovnu. Příště drž kontext pro asistenta v souladu s kódem. |
| F1 Úloha a schéma | 9,5 / 10 | Schéma a pravidla porovnávání jsou konkrétní. U dispozice chybí uzavřený výčet povolených hodnot, uvedené jsou jen příklady. |
| F2 Testovací sada | 16,5 / 20 | Gold odpovědi sedí. Sada je ale příliš lehká a stylově jednotvárná, chybí v ní překlepy, ironie a delší chaotické texty. Příště přidej inzeráty, na kterých model opravdu selže. |
| F3 Evaluační skript | 24,5 / 25 | Skript má cache, retry při 429 i počítání nevalidního JSONu. Do klíče cache přidej hash obsahu promptu, jinak se po úpravě promptu použije stará odpověď. Jiná chyba HTTP než 429 a 503 shodí celý běh. README žádá všechny 4 klíče, ale skript je neověřuje a chybějící pole počítá jako null. |
| F4 Experimenty | 13 / 15 | Tři modely, v2 i dva běhy na test sadě jsou v tabulce a čísla odpovídají summary.json. Chybí slovní porovnání v1 a v2 a vysvětlení, proč jsou všechny modely z jednoho poskytovatele. |
| F5 Rozbor a závěr | 7,5 / 15 | Rozbor chyb popisuje, co dělají obecné modely, ne co tvé modely vrátily. Když žádná chyba nenastala, napiš to a rozeber nejblíž selhání, třeba případ s nejvíc tokeny. U ceny dohledej konkrétní ceník na OpenRouteru a v sekci AI asistent uveď, jaké modely v OpenCode šly a kde selhaly. |
| Bonus: Vlastní dashboard | +1,5 | |
| Bonus: Konzistence | +2,5 | |
| Bonus: LLM jako hodnotitel | +1 | |

## Zpětná vazba

Odevzdání je kompletní a funkční: 25 gold odpovědí sedí, skript má cache i retry a čísla v README odpovídají results/summary.json. Slabé místo je, že všechny běhy skončily na 100 %, takže měření nic nerozliší.

### Co se povedlo

- src/eval.py: cache podle hashe, retry při 429 a započítání nevalidního JSONu do metrik.
- README: schéma a pravidla porovnávání po polích včetně striktního null.
- data/dev.jsonl a test.jsonl: všech 25 správných odpovědí je ověřitelných a bez chyby.
- Výpočet ceny z naměřených 490 vstupních a 54 výstupních tokenů na dotaz je aritmeticky správně.

### Co příště zlepšit

- Přidej záludnější případy (překlepy, ironie, dlouhé chaotické texty, dvě ceny), aby modely nedávaly 100 %.
- Rozbor chyb piš z vlastních výstupů modelů, a když chyba nenastala, řekni to a rozeber nejbližší problém.
- V bonusu LLM hodnotitel musí lidské skóre dávat člověk ke každému shrnutí, ne konstanta 5 v kódu.
- V sekci AI asistent popiš konkrétní modely v OpenCode, přepínání a selhání, a cenu dohledej v ceníku OpenRouteru.
- Když doporučuješ Qwen s promptem v1, změř právě tuhle kombinaci i na test sadě.
- V dashboardu přidej grafy přesnosti po polích, v1 proti v2 a dev proti test a souhrnné karty počítej ze summary.json.
