## Základní popis editoru
Editor je rozdělen na několik částí. Na levé straně obrazovky je část pro samotné psaní dokumentu v jazyce _Markdown_. Na pravé straně je k dispozici živý náhled dokumentu. Velikost těchto částí se dá libovolně měnit. V horní části editoru je lišta s tlačítky.

## Syntaxe
* klasická _Markdown_ syntaxe: 
* _Mermaid_: 

### Písmo
* tučné `++ text ++`
* kurzíva `~~ text ~~`
* podtržené `__ text __`
* přeškrtnuté `-- text --`
* strojopis ```` ``` text ``` ````

### Zarovnat
* doleva `{{ \n text`
* na střed `}{ \n text`
* do bloku `{} \n text`
* doprava `}} \n text`

### Seznam
* číslovaný `1. text`
* odrážkový `- text`

### Vkládání
* komentář `//text` - je vidět v preview, při extportu vidět není (nevytiskne se)
* anotace `@[text]` - následuje za nadpisem, podle anotací lze vybrat části, které chceme exportovat
* tabulka - kliknutím na příslušné tlačítko se otevře plovoucí okno pro tvorbu a vyplnění tabulky
* include `{!  !}`
* obrázek `![alt text](image path "Tooltip text")`
* graf - ```` ```graph \n\n``` ```` + tlačítko `Render Mermaid` musí být zelené (zapnuté)