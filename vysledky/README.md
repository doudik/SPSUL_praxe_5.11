# Výsledky praxe Evals

Praxe 6. 11. 2026, zadání je v [hlavním README](../README.md). V tabulce si najdi své GitHub jméno, v odkazu je podrobná zpětná vazba k tvému odevzdání.

## Jak se hodnotilo

Body jsou podle tabulky ze zadání, převod na známku: 90+ = 1, 75+ = 2, 60+ = 3, 45+ = 4, méně = 5. Bonusy doplňují nejvýš do 100 bodů.

Každé odevzdání prošlo dvěma koly kontroly s pomocí AI podle společného rozpisu bodů, součty a známku počítá skript. Kód se nespouštěl, čísla se ověřovala ze souborů v `results/`. Konečnou známku potvrzuje učitel.

## Výsledky

| GitHub | Úloha | PR | F0 | F1 | F2 | F3 | F4 | F5 | Bonus | Srážky | Body | Známka | Zpětná vazba |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BirLukas | Bug reporty | [#2](https://github.com/doudik/SPSUL_praxe_5.11/pull/2) | 14 | 10 | 18,5 | 25 | 14 | 12 | 0 | 0 | **93,5** | **1** | [otevřít](BirLukas.md) |
| Bone-228 | SMS zprávy: phishing a typ podvodu | [#6](https://github.com/doudik/SPSUL_praxe_5.11/pull/6) | 15 | 9 | 16 | 24,5 | 8 | 8 | 0 | 0 | **80,5** | **2** | [otevřít](Bone-228.md) |
| JirikCZ69 | Inzeráty bytů | [#5](https://github.com/doudik/SPSUL_praxe_5.11/pull/5) | 14,5 | 9,5 | 16,5 | 24,5 | 13 | 7,5 | 5 | 0 | **90,5** | **1** | [otevřít](JirikCZ69.md) |
| koritkek | Zprávy o počasí | [#9](https://github.com/doudik/SPSUL_praxe_5.11/pull/9) | 15 | 10 | 17 | 25 | 15 | 14 | 3 | 0 | **99** | **1** | [otevřít](koritkek.md) |
| Lukynecek | Komentáře na fóru (typ, skóre toxicity, akce) | [#4](https://github.com/doudik/SPSUL_praxe_5.11/pull/4) | 3 | 4,5 | 15,5 | 22 | 3 | 11,5 | 0 | -5 | **54,5** | **4** | [otevřít](Lukynecek.md) |
| proky24 | Inzeráty aut | [#3](https://github.com/doudik/SPSUL_praxe_5.11/pull/3) | 15 | 9 | 19 | 24,5 | 14,5 | 14,5 | 0 | 0 | **96,5** | **1** | [otevřít](proky24.md) |
| Radikulit | Jídelníček: název jídla, kategorie, alergeny | [#7](https://github.com/doudik/SPSUL_praxe_5.11/pull/7) | 9 | 9 | 17 | 21,5 | 1 | 6 | 0 | 0 | **63,5** | **3** | [otevřít](Radikulit.md) |
| VilemMaly | Hlášení závad v učebně | [#8](https://github.com/doudik/SPSUL_praxe_5.11/pull/8) | 15 | 9,5 | 19 | 25 | 14 | 11,5 | 4,5 | 0 | **98,5** | **1** | [otevřít](VilemMaly.md) |
| Witryx | Objednávky v pizzerii | [#1](https://github.com/doudik/SPSUL_praxe_5.11/pull/1) | 14 | 9,5 | 16,5 | 25 | 15 | 13,5 | 0 | 0 | **93,5** | **1** | [otevřít](Witryx.md) |

Maxima: F0 15, F1 10, F2 20, F3 25, F4 15, F5 15.

## Třída v číslech

Průměr 85,6 bodu. Známky: 1: 6×, 2: 1×, 3: 1×, 4: 1×, 5: 0×.

| Část | Průměr | Max | Úspěšnost |
|---|---|---|---|
| F0 Nástroje a klíče | 12,7 | 15 | 85 % |
| F1 Úloha a schéma | 8,9 | 10 | 89 % |
| F2 Testovací sada | 17,2 | 20 | 86 % |
| F3 Evaluační skript | 24,1 | 25 | 96 % |
| F4 Experimenty | 10,8 | 15 | 72 % |
| F5 Rozbor a závěr | 10,9 | 15 | 73 % |

## Co se nejčastěji opakovalo

- Testovací sady byly často moc lehké nebo jednotvárné. Když model dává všude 100 %, měření nic nerozliší. Přidej překlepy, ironii, chybějící údaje a delší chaotické texty.
- Klíč mezipaměti obsahoval jen název promptu, ne jeho text. Po úpravě `v1.txt` by se pak použila stará odpověď, do klíče patří hash obsahu promptu.
- Tři modely od jednoho poskytovatele jsou v pořádku, ale README má vysvětlit proč.
- Sekce o AI asistentovi bývala obecná. Patří do ní konkrétní modely, kdy a proč se přepínalo a kde asistent selhal.
- Cena pro 10 000 dotazů se má počítat z tokenů naměřených u modelu, který doporučuješ, a z ceny právě toho modelu.
- Pravidla a příklady v `v2` stav jen na chybách z dev sady. Test sada se při ladění neotvírá, jinak finální měření nic neříká.
