# Hodnocení praxe Evals: BirLukas

Úloha: Bug reporty ([Pull Request #2](https://github.com/doudik/SPSUL_praxe_5.11/pull/2))

**Známka: 1** (93,5 bodu ze 100)

| Část | Body | Komentář |
|---|---|---|
| F0 Nástroje a klíče | 14 / 15 | Soubory z Fáze 0 jsou na místě a klíče v repozitáři nejsou. AGENTS.md ale odkazuje na `openai`, `python-dotenv`, `.venv` a `--dry-run`, což skript nepoužívá, takže asistenta spíš mate. V README chybí popis, jak se OpenCode rozjel. |
| F1 Úloha a schéma | 10 / 10 | Schéma i pravidla porovnávání jsou přesná a odpovídají tomu, co skript opravdu dělá. Popsat navíc, kdy se u `chybova_hlaska` shoda uzná (podřetězec na obě strany), by pravidla dotáhlo. |
| F2 Testovací sada | 18,5 / 20 | Záludné případy s ironií (dev 7, test 19), slangem (dev 8) a kořenovou příčinou (dev 9, test 21) jsou povedené, jen test 20 je přímočarý výpadek s kódem 503 a označení `tezky` si nezaslouží. U dev 4 není o opakování ani trvání žádná zmínka, takže podle tvého pravidla patří `reprodukovatelny` spíš na `null`, nebo do pravidel doplň, že trvající výpadek znamená `true`. Texty mají 136 až 253 znaků a většinou stejný věcný tón, příště přidej krátké nedbalé i delší vícevětné vstupy. |
| F3 Evaluační skript | 25 / 25 | Skript pokrývá všechny body zadání a čísla odpovídají přepočtu ze surových odpovědí. Zápis surových odpovědí včetně `parsed` a hodnocení po případech umožňuje chyby snadno dohledat. |
| F4 Experimenty | 14 / 15 | Porovnání modelů, v2 a finální měření na test sadě jsou kompletní a tabulka sedí. Všechny tři modely jsou z Groqu a README nevysvětluje proč, příště napiš, jestli nešla registrace u dalších poskytovatelů. |
| F5 Rozbor a závěr | 12 / 15 | Rozbor chyb vysvětluje důvod a u případu 24 poctivě přiznává nejednoznačnost zadání, výpočet ceny z naměřených tokenů je správný. U dev 7 ale README tvrdí, že chybu vyřešil v2, jenže v2 na gpt-oss-20b neběžel a qwen měl tento případ správně už s v1. Sekce o AI asistentovi je obecná: chybí, které modely v OpenCode běžely, kdy a proč se přepínalo a kde asistent selhal. |

## Zpětná vazba

Odevzdání je úplné: skript, mezipaměť, tři modely, v2 i finální měření na test sadě. Čísla v README odpovídají surovým odpovědím v results/ a klíče v repozitáři nejsou.

### Co se povedlo

- src/eval.py: mezipaměť podle poskytovatele, modelu, promptu a vstupu, retry při 429 a nevalidní JSON, který běh neshodí.
- Záludné případy s ironií (dev 7, test 19), slangem (dev 8) a kořenovou příčinou (dev 9, test 21).
- Rozbor chyb u případu 24 přiznává, že zadání je u fyzických incidentů nejednoznačné, a výpočet ceny (3,14 USD za 10 000 dotazů) z naměřených tokenů je správný.

### Co příště zlepšit

- Sadu zpestři: texty mají podobnou délku i tón, přidej krátké nedbalé nebo mnohoznačné vstupy. Označení `tezky` dávej jen skutečně záludným případům (test 20 je přímočarý).
- Pravidla a few-shot příklady ve v2 stav jen na chybách z dev sady a test sadu při ladění vůbec neotvírej. Až tak má finální měření vypovídací hodnotu.
- AGENTS.md uveď podle skutečnosti (jen standardní knihovna, bez --dry-run) a v README popiš, které modely v OpenCode běžely, kdy a proč se přepínalo a kde asistent selhal.
- Když jsou všechny tři modely z jednoho poskytovatele, napiš proč. U ceny přidej odkaz na zdroj.
