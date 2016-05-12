## Základní popis editoru
Editor je rozdělen na několik částí. Na levé straně je informační panel obsahující seznam komentářů, obsah dokumentu a seznam souborů v repositáři. Uprostřed obrazovky je část pro samotné psaní dokumentu v jazyce _Markdown_. Na pravé straně je k dispozici živý náhled dokumentu. Velikost těchto částí se dá libovolně měnit. V horní části editoru je lišta s tlačítky.

## Syntaxe
Syntaxe pro vytváření dokumentů v jazyce _Markdown_ je klasická pouze s drobnými úpravami a rozšířeními, které jsou popsané níže.
* _Markdown_ syntaxe: https://daringfireball.net/projects/markdown/syntax
* rozdíly v syntaxi: https://pythonhosted.org/Markdown/#differences
* _Mermaid_ sytaxe: https://knsv.github.io/mermaid/#flowcharts-basic-syntax

### Písmo
* tučné `++ text ++`
* kurzíva `~~ text ~~`
* podtržené `__ text __`
* přeškrtnuté `-- text --`
* strojopis ```` ``` text ``` ````

### Zarovnání
Před i za každým znakem zarovnání musí být prázdný řádek.
* doleva `{{`
* na střed `}{`
* do bloku `{}`
* doprava `}}`

### Vkládání
* komentář `//text` - je vidět v živém náhledu, při exportu vidět není (nevytiskne se)
* anotace `@[text]` - podle anotací lze vybrat části, které chceme exportovat nebo tisknout
* tabulka - kliknutím na příslušné tlačítko se otevře plovoucí okno pro tvorbu a vyplnění tabulky
* include `{!  !}` - slouží pro vkládání  jiných dokumentů. V živém náhledu nejsou dokumenty vkládány.
* obrázek `![alt text](image url path "Tooltip text")`
* Mermaid graf ```` ```graph \n \n``` ```` Pro vykreslování grafů musí být tlačítko Render Mermaid zelené
* Obsah dokumentu `[TOC]` Zobrazí obsah dokumentu

## Verzování
Pro verzování dokumentů je potřeba se přihlásit. Přihlašování probíhá přes GitHub. Po přihlášení je potřeba zadat jméno týmu nebo uživatele, který vlastní repositáře. Jméno se zadává v dialogu, který se zobrazí tlačítkem "Set user". Po zadání jména se zobrazí repositáře zadaného uživatele. Vybraný repositář se nahraje do editoru.

### Commit a push
Commit a push se provede tlačítkem "Commit". Aktuálně otevřený soubor je nahrán na GitHub. Výsledek operace je zobrazen v dialogu.

### Reset
Tlačítkem "Reset" se pracovní verze v aplikaci přemaže poslední úspěšně nahranou verzí na GitHubu.