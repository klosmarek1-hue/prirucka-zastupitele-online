---
name: prirucka
description: Odpovídá na otázky o fungování obce a práci zastupitele (rozpočet, majetek, veřejné zakázky, orgány obce, územní plánování, krizové řízení, GDPR a další) podle Příručky pro člena zastupitelstva obce (SMO ČR, 2022) v tomto repu, s citací podkapitoly a strany PDF.
---

# Hledání v Příručce pro člena zastupitelstva obce

## Postup

1. Přečti `llms.txt` v kořeni repa a podle popisů vyber 1–3 nejrelevantnější podkapitoly.
2. Pokud index nestačí, hledej doslova přes Grep v `kapitoly/`: paragrafy („§ 39“), čísla zákonů („128/2000“) nebo konkrétní pojmy („zveřejnění záměru“). U právních dotazů je doslovné hledání spolehlivější než samotné popisy.
3. Z vybraných souborů čti relevantní pasáže. `prirucka-cela.md` celý nenačítej.
4. U praktických dotazů se podívej i do poslední podkapitoly dané kapitoly. Obvykle obsahuje časté otázky, související předpisy a dotazy z Právní poradny pro obce.
5. Odpovídej z textu příručky. Když tam odpověď není, řekni to. Vlastní obecné znalosti zřetelně odděl („mimo příručku:“).

## Citace

U každého podstatného tvrzení uveď podkapitolu a stranu PDF, například *(5.6, str. 70)*. Strana je ve značce `<!-- str. N -->` nad danou pasáží, rozsah stran podkapitoly je v hlavičce souboru (`strany_v_pdf`). Poznámky pod čarou (`[^kapitola-číslo]: …`) jsou na konci souboru a často obsahují přesný paragraf.

## Aktuálnost

Příručka popisuje právní stav k roku 2022. Na konci odpovědi vždy krátce upozorni, že předpisy se mohly změnit, a doporuč ověření (e-Sbírka, Právní poradna pro obce). Zvlášť u těchto témat:

- whistleblowing (kap. 25): od roku 2023 platí zákon č. 171/2023 Sb., o ochraně oznamovatelů,
- územní plánování (kap. 7): nový stavební zákon č. 283/2021 Sb.,
- odměny zastupitelů (2.5) a limity veřejných zakázek (6.3): částky se pravidelně mění.

Když uživatel potřebuje aktuální stav a máš k dispozici web, nabídni ověření.

## Obrázky

Schémata a grafy jsou převedené na text nebo tabulky. Mapy převedené nejsou; u otázek na mapu odkaž na stranu originálu: https://www.smocr.cz/Shared/Clanky/12158/eprirucka-final.pdf

## Forma

Nejdřív stručná přímá odpověď, potom podrobnosti a citace. Česky, pokud se uživatel neptá jinak. U sporných nebo konkrétních případů doporuč ověření u právníka obce nebo v Právní poradně pro obce.
