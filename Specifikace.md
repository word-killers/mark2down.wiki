Verze 1.1

##1. Úvod

###1.1 Předmět specifikace
Cílem je co nejvíce zjednodušit a zpřehlednit tvorbu a verzování projektových dokumentů. Snazší verzování a editace dokumentů (oddělený styl a obsah - nedochází k "rozbíjení" stylu např. každý nadpis jiný) než u rozšířených editorů jako např. _MS Word, OpenOffice_.

###1.2 Typografické konvence
Veškeré názvy editorů apod. jsou psány _italikou_.

###1.3 Cílové publikum
Zadavatel, malé týmy vývojářů (cca do 10 členů), manažeři.

###1.4 Rozsah projektu
Vytvoření online editoru _mark2down_ pro tvorbu, spravování a verzování projektové dokumentace s využitím jednoduchého značkovacího jazyka _Markdown_. Tento jazyk bude rozšířen o další symboly (pro anotace, komentáře). Bude možná integrace dokumentu do jednoho git repozitáře.

###1.5 Odkazy
* syntaxe _Markdown_: https://daringfireball.net/projects/markdown/syntax
* _web.py_: http://webpy.org
* _Mermaid_: http://knsv.github.io/mermaid/

##2. Obecný popis

###2.1 Kontext systému
V editoru budou použity též části již existujícího editoru (primárně _Markdown Plus_, popř. _PageDown_) plus naše vylepšení pro snadnější a přehlednější vytváření projektových dokumentů (anotace, komentáře, ...).

###2.2 Funkce produktu
Vytváření a generování projektových dokumentací. 

**Konkrétní funkce produktu:**
* anotace - rozdělení dokumentu do bloků, možnost výběru bloků při exportu
* komentáře - možnost komentovat části dokumentu
* tabulky - snadná správa tabulek pomocí plovoucího okna (uživatel nemusí tabulku vytvářet _Markdown_ značkami)
* obrázky, grafy - vkládání
* šablony dokumentů, snippety
* export - _HTML, PDF_
* share link - odkaz na dokument jen pro čtení

###2.3 Třídy uživatelů
* malé týmy vývojářů (cca do 10 členů)
* manažeři

Potřeba dobrého verzování dokumentů, spoluvytváření dokumentů, snadná editace.

###2.4 Provozní prostředí
Program poběží na serveru a přístup k aplikaci bude za pomoci webového prostředí.

###2.5 Omezení návrhu a implementace
Použití _JavaScriptu_ ve frontendu - na straně uživatele jde v prohlížeči dělat skripty jen v _JavaScriptu_.

###2.6 Uživatelská dokumentace
Uživatelská dokumentace bude dostupná online z editoru (základy syntaxe _Markdownu_), složitější věci jen odkazem na jejich dokumentaci (použití _Mermaid_, ...).

##3. Funkce systému
**Stupnice použitých priorit:**
* vysoká: nezbytně nutné - nejdůležitější funkce a požadavky
* střední: řeší se hned po funkcích s vysokou prioritou
* nízká: tyto problémy se boudou řešit až jako poslední (kdyby nám zbyl čas)

###3.1 Živý náhled

####3.1.1 Popis a priorita
V editoru bude k dispozici živý náhled. Na levé straně obrazovky bude editovatelný text v _Markdownu_ a na pravé straně bude živý náhled odpovídající šířce papíru formátu zhruba A4 (nemusí odpovídat na 100%). Priorita této funkce je vysoká.

####3.1.2 Události a odpovědi
Náhled bude posuvný společně s editovaným textem. Náhled se aktualizuje jakmile uživatel přestane psát na dobu delší než je 1 sekunda.

####3.1.3 Funkční požadavky
Náhled bude možné skrýt a pro zařízení s malým rozlišením bude náhled skrytý defaultně. Pro jeho zobrazení bude uživatel muset zmáčknout tlačítko pro zobrazení náhledu.

###3.2 Export výsledného dokumentu
####3.2.1 Popis a priorita
Dokument bude možné exportovat do _HTML_ nebo do _PDF_. Funkce má vysokou prioritu.

####3.2.2 Funkční požadavky
Při exportu bude možné vybrat jaké části dokumentu se budou tisknout. Toho dosáhneme za pomoci anotací - bude vytvořena nová značka **@[**.........**]**. Též vysoká priorita.

###3.3 Přihlášení a možnost verzování
####3.3.1 Popis a priorita
Do systému bude možno se přihlásit účtem z _GitHubu_. Po přihlášení bude možné dokument verzovat. Funkce má vysokou prioritu.

####3.3.2 Funkční požadavky
* přihlášení bude probíhat přes _OAuth_
* po přihlášení bude možné vidět obsah repozitáře (střední priorita)
* stejná přístupová práva k souborům jako na _GitHubu_ (nemá-li uživatel právo upravovat na _GitHubu_, nemá právo upravovat ani v naší aplikaci)

###3.4 Vkládání grafů
Za pomoci _Mermaid_ bude možné vytvářet a vkládat grafy do dokumentu. Priorita této funkce je vysoká.

###3.5 Vytváření a editace tabulek
Pro vytváření a úpravu tabulek bude možné otevřít plovoucí okno, ve kterém bude grafická tabulka se zadanými hodnotami a po potvrzení se vygeneruje _Markdown_ kód odpovídající vytvořené tabulce. Funkce má nízkou prioritu.

###3.6 Vytváření a vyplňování šablon, snippetů
Uživatel si může vytvářet šablony nebo snippety a ty následně vyplňovat. Funkce se střední prioritou. 

###3.7. Komentáře - komentování dokumentu
Možnost komentovat části dokumentu. Tato funkce se využije zejména když na dokumentu pracuje více pracovníků. Bude vytvořena nová značka pro komentáře - dvě lomítka **//**. Vysoká priorita.

###3.8 Sdílení dokumentu pomocí odkazu
Autor dokumentu bude moci komukoliv zaslat odkaz s jeho náhledem. Po otevření odkazu bude moci uživatel vidět dokument bez nutnosti přihlášení, ale nebude možné jej editovat. Střední priorita.

##4. Požadavky na vnější rozhraní

###4.1 Uživatelská rozhraní
![](https://github.com/word-killers/notes/blob/master/Schr%C3%A1nka02.jpg)

###4.2 Softwarová rozhraní
Využití _Python, web.py, Markdown_ (knihovna pro Python), _GitHub_ (_OAuth_, v _Pythonu_). Systém poběží na serveru na _Linuxu_ (_Lighttpd_ nebo _Apache_).

###4.3 Komunikační rozhraní
Komunikace bude probíhat přes prohlížeč. Podporované prohlížeče: _Firefox 45.0.1, Google Chrome 49.0.2623.75, Opera 36.0.2130.32_ (poslední dostupné verze k 22.3.2016). Nutnost podpory _JavaScriptu_ v prohlížeči. Pro komunikaci postačí HTTP 1.x protokol.

##5. Další parametrické (mimofunkční) požadavky

###5.1 Výkonnostní požadavky
Uživatelsky přijatelná odezva při schopnosti jednoho serveru obsluhovat více uživatelů.

###5.2 Bezpečnostní požadavky
Autentizace uživatelů pomocí _OAuth - GitHub_. Bude možné přidělovat oprávnění k prohlížení/zápisu uživatelů do repozitáře.

###5.3 Kvalitativní parametry
* pokrytí testy alespoň 60% kódu
* integrační testy (_circle-ci_ nebo _travis-ci_)

##6. Ostatní požadavky

###6.1 Automatická instalace závislostí
Vytvoření instalačního balíčku, kdy po jeho spuštění se naistaluje nejenom náš program, ale i veškeré potřebné závislosti.