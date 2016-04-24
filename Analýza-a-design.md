Verze 1.1

## 1. Úvod
Tento dokument má popisovat návrh softwarového systému. Nejprve bude popsán kontext systému a celková architektura systému. Poté následuje návrh systému. Poslední oddíl dokumentu obsahuje přidělení jednotlivých částí (tříd nebo modulů) programátorům.

Návrh systému slouží jako kostra pro implementaci a jako dokumentace pro jeho pozdější údržbu.

### 1.1 Účel systému
Systém bude umožňovat snazší verzování a editaci projektových dokumentů (oddělený styl a obsah - nedochází k "rozbíjení" stylu, např. každý nadpis je jiný) než u rozšířených editorů jako např. _MS Word_, _OpenOffice_.

### 1.2 Odkazy na další dokumenty
* specifikace požadavků - https://github.com/word-killers/mark2down/wiki/Specifikace
* syntaxe _Markdown_: https://daringfireball.net/projects/markdown/syntax
* _web.py_: http://webpy.org - implementace webového serveru v pythonu, který je používán i v produkčním nasazení (např. _reddit.com, yandex.ru_, ...)
* _Mermaid_: http://knsv.github.io/mermaid/ - vkládání grafů pomocí knihovny Mermaid

## Kontext a architektura systému


### 2.1 Kontext systému
<table class="image">
<caption align="bottom">Obrázek 1: Diagram případů užití</caption>
<tr><td><img src="https://raw.githubusercontent.com/wiki/word-killers/mark2down/diagrams/use-case.png" alt="use-case"/></td></tr>
</table>

### 2.2 Architektura systému, přehled podsystémů
<table class="image">
<caption align="bottom">Obrázek 2: Třívrstvá architektura</caption>
<tr><td><img src="https://raw.githubusercontent.com/wiki/word-killers/mark2down/diagrams/architektura.png" alt="architektura"/></td></tr>
</table>

### 2.3 Zvolené technologie, programovací jazyky a důvody použití
* _python_ - dostatečné množství dostupných (potřebných) knihoven pro _markdown_, existuje sice referenční implementace v _Perlu_, ale _python_ je mnohem přehlednější a rozšířenější než _Perl_ a existuje dokonce více knihoven pro _markdown_ v _pythonu_, existují i hotové rozšíření a _python_ samotný je snadný, citelný a zaměřený na rychlý vývoj
* _html_ - pro realizaci webové aplikace
* _javascript_ - nejpřijatelnější volba pro tvorbu interaktivních stránek
* _Markdown_ - značkovací jazyk, ve kterém je dokument psán
* _GitHub_ - verzování dokumentu (repozitář -> dokument)

## 3. Typy informací zpracovávané systémem
[Export výsledného dokumentu](https://github.com/word-killers/mark2down/wiki/Specifikace#32-export-v%C3%BDsledn%C3%A9ho-dokumentu-vysok%C3%A1) je popsán v dokumentu Specifikace.

## 4. Návrh systému
<table class="image">
<caption align="bottom">Obrázek 3: Diagram datových toků</caption>
<tr><td><img src="https://raw.githubusercontent.com/wiki/word-killers/mark2down/diagrams/DFD.png" alt="DFD"/></td></tr>
</table>

<table class="image">
<caption align="bottom">Obrázek 4: Diagram modulů</caption>
<tr><td><img src="https://raw.githubusercontent.com/wiki/word-killers/mark2down/diagrams/moduly.png" alt="moduly"/></td></tr>
</table>

<table class="image">
<caption align="bottom">Obrázek 5: Diagram nasazení</caption>
<tr><td><img src="https://raw.githubusercontent.com/wiki/word-killers/mark2down/diagrams/nasazeni.png" alt="nasazení"/></td></tr>
</table>

<table class="image">
<caption align="bottom">Obrázek 6: Znázornění komunikace mezi Editorem a GitHubem pro přihlášení uživatele</caption>
<tr><td><img src="https://raw.githubusercontent.com/wiki/word-killers/mark2down/diagrams/autentizace.png" alt="autentizace"/></td></tr>
</table>

## 5. Přiřazení modulů programátorům
* extensions - Tomáš Šimandl
* server - Jan Samek, Jiřina Chocholková
* authentication - Jan Samek