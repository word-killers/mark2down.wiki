Verze 1.0

## 1. Úvod
Tento dokument má popisovat návrh softwarového systému. Nejprve bude popsán kontext systému a celková architektura systému. Poté následuje návrh systému. Poslední oddíl dokumentu obsahuje přidělení jednotlivých částí (tříd nebo modulů) programátorům.

Návrh systému slouží jako kostra pro implementaci a jako dokumentace pro jeho pozdější údržbu.

### 1.1 Účel systému
Systém bude umožňovat snazší verzování a editaci projektových dokumentů (oddělený styl a obsah - nedochází k "rozbíjení" stylu, např. každý nadpis je jiný) než u rozšířených editorů jako např. _MS Word_, _OpenOffice_.

### 1.2 Odkazy na další dokumenty
* syntaxe _Markdown_: https://daringfireball.net/projects/markdown/syntax
* _web.py_: http://webpy.org
* _Mermaid_: http://knsv.github.io/mermaid/

## Kontext a architektura systému


### 2.1 Kontext systému
![Obrázek _ Diagram případů užití](https://github.com/word-killers/notes/blob/master/diagrams/use-case.png)

### 2.2 Architektura systému, přehled podsystémů
![Obrázek _ Třívrstvá architektura](https://github.com/word-killers/notes/blob/master/diagrams/architektura.png)

### 2.3 Zvolená technologie, programovací jazyk, atd., důvody
* _phyton_ - dostatečné množství dostupných (potřebných) knihoven
* _html_ - pro realizaci webové aplikace
* _javascript_ - nejpřijatelnější volba pro tvorbu interaktivních stránek

## 3. Typy informací zpracovávané systémem
[Export výsledného dokumentu](https://github.com/word-killers/mark2down/wiki/Specifikace) je popsán v dokumentu Specifikace.

## 4. Návrh systému
![Obrázek _ Diagram datových toků](https://github.com/word-killers/notes/blob/master/diagrams/DFD.png)

![Obrázek _ Diagram nasazení](https://github.com/word-killers/notes/blob/master/diagrams/nasazeni.png)

![Obrázek _ Autentizace](https://github.com/word-killers/notes/blob/master/diagrams/autentizace.png)

## 5. Přiřazení modulů programátorům