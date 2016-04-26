}{

# Návrh způsobu testování a typů testů

{{

Veškeré testy budou automaticky spuštěny po každém commitu na GitHubu. Výsledeky testů bude vidět na adrese <https://travis-ci.org/word-killers/mark2down> a pokrytí kódu testy bude na adrese <https://codecov.io/github/word-killers/mark2down?branch=master>. K automatickému spuštění bude využit Travis CI a pro zobrazení pokrytí budeme používat Codecov.

## Jednotkové testy
###Javascript
Kód napsaný v JavaScriptu bude otestován za pomoci jednotkových testů. Funkce, jejichž otestování by bylo složitější než samotná funkce budou otestovány až v integračních testech. Pro otestování bude využit QUnit což je Javascript framework pro jednotkové testy.
###Python
Opět se poude testovat jednotkovými testy. Testovány budou převážně rozšiřující moduly pro Markdown v Pythonu.

## Integerační testy
Pro otestování využijeme Selenium. Selenium je nástoroj pro automatické testování webových stránek. Testovat se bude správná funkce všech komponent na hlavní obrazovce. Testy budou rovněž napsány v jazyce Python.
