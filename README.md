# Hlídání rezervací kempu Matylda

> **Stav 14. 12. 2026: VYPNUTO — monitoring není funkční.** Web vrací bezpečnostní ověření, které odmítá automatický prohlížeč. Test prostého HTTP načtení i test Chromia na GitHubu selhaly. Workflow je ručně vypnuté, aby neposílalo opakované chybové e-maily. Testovací Issue č. 1 vzniklo úspěšně; to potvrzuje jen vytvoření upozornění na GitHubu, nikoli doručení do e-mailové schránky ani funkčnost sledování rezervací. Níže je popis připravené konfigurace. Před opětovným zapnutím je nutné vyřešit povolený přístup ke stránce a úspěšně ověřit kontrolu.

Kontrolovaná stránka: https://www.matyldamost.cz/rezervace

[![Kontrola](https://github.com/Zmrdobijec/matylda-rezervace/actions/workflows/matylda.yml/badge.svg)](https://github.com/Zmrdobijec/matylda-rezervace/actions/workflows/matylda.yml)

- Plán: každých 15 minut, v minutách 07, 22, 37 a 52 každé hodiny. GitHub může běh zpozdit nebo vynechat; nejde o záruku doručení do 15 minut.
- Běží na serverech GitHubu, počítač majitele může být vypnutý.
- Standardní GitHub Actions ve veřejném repozitáři jsou zdarma. Žádné AI, AI tokeny ani API klíč OpenAI se nepoužívají.
- Stránku načítá běžný prohlížeč Chromium. Pokud web načtení zablokuje, kontrola ohlásí chybu; nevyhodnotí ji jako otevřené rezervace.

## Upozornění

Jakmile ze stránky zmizí oznámení o pozastavených rezervacích, automat vytvoří jedno Issue s odkazem a označí i přiřadí majitele účtu. Jde o včasné upozornění na změnu: dokončení rezervace ani volný konkrétní termín automat nepotvrzuje.

Pro e-mailové doručování ponechte zapnuté e-mailové notifikace v Settings → Notifications a v tomto repozitáři Watch → Custom → Issues. Doručení do schránky ověřte zkušebním upozorněním označeným [TEST].

Při třech po sobě jdoucích chybách se vytvoří také upozornění, že je potřeba hlídání zkontrolovat. E-mailové notifikace Actions jsou nastavené pouze na neúspěšné běhy.

## Historie a ovládání

- Karta Actions: výsledek každého běhu a čas skutečné kontroly.
- status.json: poslední uložený stav; při běžném provozu se aktualizuje jednou denně, při změně nebo chybě ihned. Denní zápis udržuje aktivitu repozitáře.
- Run workflow: ruční kontrola; volba „Poslat zkušební upozornění“ vytvoří testovací Issue pouze jednou.
- Vypnutí: Actions → Hlidani rezervaci Matylda → nabídka se třemi tečkami → Disable workflow.

Po prvním upozornění na změnu se stejná zpráva neposílá znovu. Pro nové hlídání další sezóny je potřeba obnovit stav a odstranit nebo přejmenovat původní upozornění, případně upravit jeho titulek ve workflow.
