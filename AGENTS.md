# Popis projektu pro AI agenty

## Povinnost aktualizace

Tento soubor `AGENTS.md` je povinnou dokumentací projektu. AI agent musí tento soubor aktualizovat při **každé změně projektu**, která ovlivní soubory, chování, strukturu, závislosti nebo způsob spuštění. Aktualizace musí popisovat nové nebo upravené části co nejpřesněji. Pokud se mění pouze nerelevantní pracovní soubor, lze dokumentaci ponechat nezměněnou, ale agent má ověřit, že její obsah stále odpovídá projektu.

## Účel projektu

Jednostránková webová aplikace náhodně vybere jeden řádek ze souboru `qr.txt`, aktualizuje unix timestamp obsažený před značkou `:CS` a pomocí QR kódu zobrazí výsledný text. QR kód se obnovuje každé 2 sekundy.

## Současná struktura

- `index.html` — jediný zdrojový soubor aplikace. Obsahuje HTML, CSS i JavaScript.
- `qr.txt` — zdroj dat. Jeden řádek představuje jeden vstupní obsah QR kódu.
- `AGENTS.md` — dokumentace projektu pro AI agenty.

## Soubor qr.txt

Každý řádek má očekávaný formát:

```text
...:<unix timestamp>:CS
```

Unix timestamp je poslední číselná část před `:CS`, například:

```text
3:F:3:212830:0:0:0:WGO6BVR6M2KBICLFRHAJWUK4DU:1796598220:CS
```

Při generaci se musí zachovat celý řádek kromě této číselné části; timestamp se nahradí aktuální hodnotou získanou jako `Math.floor(Date.now() / 1000)`.

## Chování aplikace

1. Stránka načte seznam řádků ze `qr.txt`.
2. Náhodným výběrem se zvolí právě jeden řádek při inicializaci stránky.
3. Funkce `replaceTimestamp(line)`:
   - najde poslední výskyt `:CS`,
   - vezme prefix před `:CS`,
   - nahradí poslední číselnou část po dvojtečce aktuálním unix timestampem,
   - ponechá vše od `:CS` dál stejné.
4. Výsledný text se předá knihovně QRCode.
5. QR kód se znovu vygeneruje pomocí `setInterval(generateQr, 2000)`.
6. Pod QR kódem se zobrazí aktuální timestamp.
7. Tlačítko `QR kód je již vyčerpán` volá `location.reload()` a tím spustí novou inicializaci i náhodný výběr řádku.

## Implementace v index.html

### HTML

- Jazyk stránky je nastaven na češtinu: `<html lang="cs">`.
- Hlavní obsah je `<main>` obsahující kontejner `#qr` a stavovou zprávu `#status`.
- `#qr` je role `img` a obklopuje vygenerovaný `<canvas>` nebo `<img>` vytvářený knihovnou.
- Pod stavovou zprávou je tlačítko `#renew` s textem `QR kód je již vyčerpán`.
- Pod tlačítkem je textový tip `Tip: QR kód se dá prstem posouvat.`.
- Ve spodní části stránky je `<footer>` s vysvětlujícím textem `Proč? Protože mi přijde utopické, abych si na využití pítka musel stahovat aplikaci a registrovat se.`.
- Kontejner `#qr` lze posouvat po obrazovce dotykem nebo myší pomocí pointer events.
- Kontejner `#qr` lze dvouprstým gestem zvětšovat a zmenšovat v rozmezí 160–600 px, případně podle menšího rozměru viewportu.

### CSS

- Stránka má světlé šedé pozadí, hlavní obsah `<main>` je vycentrovaný k hornímu okraji a `<footer>` je umístěn u spodního okraje stránky.
- QR kontejner má bílý obsah, zaoblené rohy a stín.
- QR obrázek nebo plátno je omezeno na šířku kontejneru.
- Stavová zpráva je vypisována pod QR kódem.
- Tlačítko má tmavé pozadí, zaoblené rohy, odsazení a zřetelný fokus pro klávesovou navigaci.
- QR kontejner má zakázané výchozí posouvání dotykem a měnitelnou pozici, omezenou na rozsah obrazovky.
- Velikost QR kontejneru se mění podle vzdálenosti dvou aktivních pointerů.
- Třída `.error` zobrazuje chybové zprávy červeně.

### JavaScript

- `embeddedLines` obsahuje zálohu aktuálních řádků ze `qr.txt`, aby stránka fungovala i při přímém otevření souboru přes `file://`.
- `replaceTimestamp(line)` ověřuje přítomnost `:CS` a existenci timestampu před touto značkou.
- `generateQr()`:
  - aktualizuje obsah,
  - odstraní předchozí QR výsledek pomocí `replaceChildren()`,
  - vytvoří nový `QRCode`,
  - nastaví korekční úroveň `M`,
  - aktualizuje stavovou zprávu.
- `initialize()` načte `qr.txt` přes `fetch` na HTTP(S), ale při `file:` použije `embeddedLines`.
- Náhodný řádek se zvolí pouze jednou při inicializaci.
- Interval zůstává stejný pro celý běh stránky.
- Element `renewButton` je propojen událostí `click` s obsluhou `location.reload()`.
- Pointer události na `qrContainer` mění jeho pozici a drží jej uvnitř aktuálního viewportu.
- Mapa aktivních pointerů zjišťuje dvouprsté gesto a upravuje velikost kontejneru podle poměru aktuální a výchozí vzdálenosti prstů.

## Externí závislost

JavaScriptová knihovna `qrcodejs` se načítá z CDN:

```text
https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js
```

Projekt nepoužívá Node.js, balíčkový build ani jiný kompilovaný JavaScript.

## Spuštění

- Doporučený způsob: spustit adresář přes jednoduchý statický HTTP server, například `python3 -m http.server 4173`.
- Pokud je stránka otevřena přes HTTP(S), aplikace načte aktuální `qr.txt`.
- Pokud je `index.html` otevřen přímo přes `file://`, použije se vestavěná záloha `embeddedLines`.

## Pravidla pro další úpravy

- Zachovat veškerou logiku čistě v `index.html`, pokud není uživatel výslovně požádán o jinou architekturu.
- Nepřidávat Node.js ani build systém bez výslovné potřeby.
- Zachovat náhodný výběr řádku pouze jednou za načtení stránky.
- Zachovat aktualizaci timestampu a QR kódu každé 2 sekundy.
- Udržet ostatní části řádku a pořadí původních dat nezměněné.
- Při změně obsahu `qr.txt` aktualizovat i pole `embeddedLines` v `index.html`.
- Při každé změně projektu aktualizovat tento soubor `AGENTS.md`.
