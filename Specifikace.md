Verze 1.2

## 1. Úvod

### 1.1 Předmět specifikace
Cílem je co nejvíce zjednodušit a zpřehlednit tvorbu a verzování projektových dokumentů. Snazší verzování a editace dokumentů (oddělený styl a obsah - nedochází k "rozbíjení" stylu, např. každý nadpis je jiný) než u rozšířených editorů jako např. _MS Word_, _OpenOffice_.

### 1.2 Typografické konvence
Veškeré názvy editorů, jiných softwarových produktů nebo vybraných technologií jsou psány _italikou_.
Priorita požadavků je uvedena v [hranatých závorkách] u příslušných nadpisů.

### 1.3 Cílové publikum
Zadavatel, malé týmy vývojářů (cca do 10 členů), manažeři.

### 1.4 Rozsah projektu
Vytvoření online editoru _mark2down_ pro tvorbu, spravování a verzování projektové dokumentace s využitím jednoduchého značkovacího jazyka _Markdown_. Tento jazyk bude rozšířen o další symboly (pro anotace, komentáře). Bude možná integrace dokumentace do společného repozitáře s dokumentovaným projektem.

### 1.5 Odkazy
* syntaxe _Markdown_: https://daringfireball.net/projects/markdown/syntax
* _web.py_: http://webpy.org
* _Mermaid_: http://knsv.github.io/mermaid/

## 2. Obecný popis

### 2.1 Kontext systému
V editoru budou použity též části již existujícího editoru (primárně _Markdown Plus_, popř. _PageDown_) a naše vylepšení pro snadnější a přehlednější vytváření projektových dokumentů (anotace, komentáře, ...).

### 2.2 Funkce produktu
Vytváření a generování projektových dokumentací. 

**Konkrétní funkce produktu:**

* anotace - rozdělení dokumentu do bloků, možnost výběru bloků při exportu
* komentáře - možnost komentovat části dokumentu
* tabulky - snadná správa tabulek pomocí plovoucího okna (uživatel nemusí tabulku vytvářet _Markdown_ značkami)
* grafy - vkládání grafů pomocí knihovny Mermaid
* šablony dokumentů, snippety
* export - _HTML_, _PDF_
* share link - odkaz na dokument jen pro čtení

### 2.3 Třídy uživatelů
* malé týmy vývojářů (cca do 10 členů)
* manažeři

Potřeba dobrého verzování dokumentů, spoluvytváření dokumentů, snadná editace.

### 2.4 Provozní prostředí
Aplikace poběží na webovém serveru (_Lighttpd_ nebo _Apache_) v OS _Linux_, uživatel k ní bude přistupovat z webového prostředí. K běhu je potřeba _Python_ verze 2.7 a vyšší (ale nikoliv verze 3), příslušné moduly pro server (_WSGI_) a další závislosti (jsou uvedeny v souboru **requirements.txt**).

### 2.5 Omezení návrhu a implementace
Použití _JavaScriptu_ ve frontendu - na straně uživatele jde v prohlížeči dělat skripty jen v _JavaScriptu_.

### 2.6 Uživatelská dokumentace
Uživatelská dokumentace bude dostupná online z editoru (základy syntaxe _Markdownu_), složitější věci jen odkazem na jejich dokumentaci (použití _Mermaid_, ...).

## 3. Funkce systému
**Stupnice použitých priorit:**

* [vysoká]: nezbytně nutné - nejdůležitější funkce a požadavky
* [střední]: řeší se hned po funkcích s vysokou prioritou
* [nízká]: tyto problémy se boudou řešit až jako poslední (kdyby nám zbyl čas)

### 3.1 Živý náhled [vysoká]
V editoru bude k dispozici živý náhled. Na levé straně obrazovky bude editovatelný text v _Markdownu_ a na pravé straně bude živý náhled odpovídající šířce papíru formátu zhruba A4 (nemusí odpovídat na 100%).

#### 3.1.1 Události a odpovědi
Náhled bude posuvný společně s editovaným textem. Náhled se aktualizuje jakmile uživatel přestane psát na dobu delší než je 1 sekunda.

#### 3.1.2 Funkční požadavky
Náhled bude možné skrýt a pro zařízení s malým rozlišením bude náhled skrytý defaultně. Pro jeho zobrazení bude uživatel muset zmáčknout tlačítko pro zobrazení náhledu.

### 3.2 Export výsledného dokumentu [vysoká]
Dokument bude možné exportovat do _HTML_ nebo do _PDF_.

#### 3.2.1 Funkční požadavky
Při exportu bude možné vybrat jaké části dokumentu se budou tisknout. Toho dosáhneme za pomoci anotací - bude vytvořena nová značka **@[**.........**]**.

### 3.3 Přihlášení a možnost verzování [vysoká]
Do systému bude možno se přihlásit účtem z _GitHubu_. Po přihlášení bude možné dokument verzovat.

#### 3.3.1 Funkční požadavky
* přihlášení bude probíhat přes _OAuth_
* stejná přístupová práva k souborům jako na _GitHubu_ (nemá-li uživatel právo upravovat na _GitHubu_, nemá právo upravovat ani v naší aplikaci)

### 3.4 Vkládání grafů [vysoká]
Za pomoci _Mermaid_ bude možné vytvářet a vkládat grafy do dokumentu.

### 3.5. Komentáře - komentování dokumentu [vysoká]
Možnost komentovat části dokumentu. Tato funkce se využije zejména když na dokumentu pracuje více pracovníků. Bude vytvořena nová značka pro komentáře - dvě lomítka **//**.

### 3.6 Vytváření a vyplňování šablon, snippetů [střední]
Uživatel si může vytvářet šablony nebo snippety a ty následně vyplňovat.

### 3.7 Zobrazení obsahu repozitáře [střední]
Po přihlášení bude možné vidět obsah repozitáře - např. strom složek a souborů.

### 3.8 Sdílení dokumentu pomocí odkazu [střední]
Autor dokumentu bude moci komukoliv zaslat odkaz s jeho náhledem. Po otevření odkazu bude moci uživatel vidět dokument bez nutnosti přihlášení, ale nebude možné jej editovat.

### 3.9 Vytváření a editace tabulek [nízká]
Pro vytváření a úpravu tabulek bude možné otevřít plovoucí okno, ve kterém bude grafická tabulka se zadanými hodnotami a po potvrzení se vygeneruje _Markdown_ kód odpovídající vytvořené tabulce.


## 4. Požadavky na vnější rozhraní

### 4.1 Uživatelská rozhraní
![](https://github.com/word-killers/notes/blob/master/Schr%C3%A1nka02.jpg)

### 4.2 Softwarová rozhraní
Využití _Python, web.py, Markdown_ (knihovna pro Python), _GitHub_ (_OAuth_, v _Pythonu_).

### 4.3 Komunikační rozhraní
Komunikace bude probíhat přes prohlížeč. Podporované prohlížeče: _Firefox 45_, _Google Chrome 49_, _Opera 36_ (poslední dostupné verze k 22. 3. 2016). Nutnost podpory _JavaScriptu_ v prohlížeči. Pro komunikaci postačí HTTP 1.1 protokol.

## 5. Další parametrické (mimofunkční) požadavky

### 5.1 Výkonnostní požadavky
Uživatelsky přijatelná odezva při schopnosti jednoho serveru obsluhovat více uživatelů.

### 5.2 Bezpečnostní požadavky
Autentizace uživatelů pomocí _OAuth - GitHub_. Bude možné přidělovat oprávnění k prohlížení/zápisu uživatelů do repozitáře.

### 5.3 Kvalitativní parametry
* pokrytí testy alespoň 60% kódu
* integrační testy (_circle-ci_ nebo _travis-ci_)

## 6. Ostatní požadavky

### 6.1 Automatická instalace závislostí
Vytvoření pythonovského instalačního balíčku (např. pypy), po jehož stažení se naistaluje nejenom náš program, ale i veškeré potřebné závislosti.