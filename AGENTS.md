# Popis projektu pro AI agenty

## Povinnost aktualizace

Tento soubor `AGENTS.md` je povinnou dokumentací projektu. AI agent musí tento soubor aktualizovat při **každé změně projektu**, která ovlivní soubory, chování, strukturu, závislosti nebo způsob spuštění. Aktualizace musí popisovat nové nebo upravené části co nejpřesněji. Pokud se mění pouze nerelevantní pracovní soubor, lze dokumentaci ponechat nezměněnou, ale agent má ověřit, že její obsah stále odpovídá projektu.

## Účel projektu

Jednostránková webová aplikace náhodně vybere jeden řádek ze souboru `qr.txt`, aktualizuje unix timestamp obsažený před značkou `:CS` a pomocí QR kódu zobrazí výsledný text. QR kód se obnovuje každé 2 sekundy.

## Současná struktura

- `index.html` — hlavní stránka aplikace. Obsahuje HTML, CSS i aplikační JavaScript a registruje service worker.
- `qr.txt` — zdroj dat. Jeden řádek představuje jeden vstupní obsah QR kódu.
- `qrcode.min.js` — lokální kopie knihovny qrcodejs používaná pro generování QR kódů i bez připojení.
- `manifest.webmanifest` — název, ikony, barvy a nastavení instalovatelné PWA.
- `service-worker.js` — ukládá aplikační prostředí a poslední dostupnou kopii `qr.txt` do Cache Storage.
- `icons/icon-192.png`, `icons/icon-512.png` — ikony PWA v požadovaných velikostech.
- `AGENTS.md` — dokumentace projektu pro AI agenty.

## PWA a offline režim

- Aplikace je instalovatelná PWA při spuštění přes HTTPS nebo na `localhost`; otevření přes `file://` service workery nepodporuje.
- Manifest nastavuje samostatné zobrazení aplikace, český název a ikony 192 × 192 a 512 × 512.
- Po instalaci service worker uloží HTML, manifest, lokální QR knihovnu, ikony a `qr.txt` do Cache Storage.
- Navigace zkusí nejprve síť a při nedostupnosti použije uloženou stránku. Ostatní soubory aplikace se obsluhují z cache, pokud jsou dostupné.
- Načtení `qr.txt` zkusí nejprve síť, aby se při připojení používaly aktuální řádky; při offline režimu použije naposledy uložený soubor. Při prvním otevření bez sítě nemusí být data v cache, v takovém případě zůstává k dispozici `embeddedLines`.
- Tlačítko instalace se zobrazí pouze tehdy, když prohlížeč vydá událost `beforeinstallprompt`.
- Při změně seznamu souborů v přednačítací cache je nutné upravit `APP_SHELL` v `service-worker.js`. Verzi `CACHE_NAME` zvyšte při změně strategie nebo při potřebě jednorázově obnovit uloženou cache.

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
2. Pokud je v URL zadán parametr `line` (případně alias `radek`) s 1-based číslem řádku (např. `?line=2`), vybere se odpovídající řádek ze seznamu a tento zdrojový řádek se zobrazí na stránce v `#source-line`. Jinak se při inicializaci náhodně zvolí jeden řádek a `#source-line` zůstane skrytý.
3. Funkce `replaceTimestamp(line)`:
   - najde poslední výskyt `:CS`,
   - vezme prefix před `:CS`,
   - nahradí poslední číselnou část po dvojtečce aktuálním unix timestampem,
   - ponechá vše od `:CS` dál stejné.
4. Výsledný text se předá knihovně QRCode.
5. QR kód se znovu vygeneruje pomocí `setInterval(generateQr, 2000)`.
6. Pod QR kódem se zobrazí aktuální timestamp.
7. Tlačítko `QR kód je již vyčerpán` volá `location.reload()` a tím spustí novou inicializaci (při použití parametru v URL zachová zvolený řádek, jinak vybere náhodný).

## Implementace v index.html

### HTML

- Jazyk stránky je nastaven na češtinu: `<html lang="cs">`.
- Hlavní obsah je `<main>` obsahující kontejner `#qr` a stavovou zprávu `#status`.
- `#qr` je role `img` a obklopuje vygenerovaný `<canvas>` nebo `<img>` vytvářený knihovnou.
- Pod stavovou zprávou je tlačítko `#renew` s textem `QR kód je již vyčerpán`.
- Pod tlačítkem je textový tip `Tip: QR kód se dá prstem posouvat.`.
- Pod tipem je prvek `#source-line` (ve výchozím stavu `hidden`), který zobrazuje vybraný zdrojový řádek pouze při zadání parametru řádku v URL.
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
- Prvek `#source-line` zobrazuje zdrojový řádek v neproporcionálním písmu na poloprůhledném bílém pozadí.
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
- `loadLinesFromFile()` vždy načte aktuální `qr.txt` pomocí `fetch` (na HTTP(S) navíc s cache-busting parametrem `_`) a rozdělí jej na neprázdné řádky.
- `initialize()` se pokusí načíst řádky přímo ze souboru `qr.txt` přes `loadLinesFromFile()`; pouze pokud přímé načtení selže v režimu `file://`, použije záložní pole `embeddedLines` (a při chybějícím řádku v takovém případě upozorní na omezení `file://`). Zkontroluje URL parametry `line` / `radek` (1-based index řádku); při platné hodnotě nastaví `selectedLine` na zvolený řádek a zobrazí ho v `#source-line`, při neplatné hodnotě vypíše chybu a bez parametru zvolí náhodný řádek se skrytým `#source-line`.
- Náhodný řádek se zvolí pouze jednou při inicializaci (pokud není zadán parametr v URL).
- Interval zůstává stejný pro celý běh stránky.
- Element `renewButton` je propojen událostí `click` s obsluhou `location.reload()`.
- Pointer události na `qrContainer` mění jeho pozici a drží jej uvnitř aktuálního viewportu.
- Mapa aktivních pointerů zjišťuje dvouprsté gesto a upravuje velikost kontejneru podle poměru aktuální a výchozí vzdálenosti prstů.

## Knihovna pro QR kódy

JavaScriptová knihovna `qrcodejs` je uložena lokálně v `qrcode.min.js` (verze 1.0.0, původní distribuce):

```text
https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js
```

Lokální kopie umožňuje vykreslit QR kód bez připojení k síti. Projekt nepoužívá Node.js, balíčkový build ani jiný kompilovaný aplikační JavaScript.

## Spuštění

- Doporučený způsob: spustit adresář přes jednoduchý statický HTTP server, například `python3 -m http.server 4173`.
- Pro instalaci PWA a service worker použít HTTPS nebo `localhost`; například `http://localhost:4173` je prohlížeči povolená zabezpečená lokální adresa.
- Aplikace se vždy nejprve pokusí načíst aktuální `qr.txt` přímo.
- Pokud je `index.html` otevřen přímo přes `file://` a prohlížeč zablokuje čtení `qr.txt`, použije se vestavěná záloha `embeddedLines`.
- Po prvním úspěšném načtení přes síť lze aplikaci otevřít a používat offline díky service workeru a lokální knihovně QR kódů.

## Pravidla pro další úpravy

- Zachovat veškerou logiku čistě v `index.html`, pokud není uživatel výslovně požádán o jinou architekturu.
- Nepřidávat Node.js ani build systém bez výslovné potřeby.
- Zachovat náhodný výběr řádku pouze jednou za načtení stránky.
- Zachovat aktualizaci timestampu a QR kódu každé 2 sekundy.
- Udržet ostatní části řádku a pořadí původních dat nezměněné.
- Při změně obsahu `qr.txt` aktualizovat i pole `embeddedLines` v `index.html`.
- Udržovat `manifest.webmanifest`, odkazy v `index.html`, seznam `APP_SHELL` v `service-worker.js` a skutečné ikony ve vzájemném souladu.
- Při každé změně projektu aktualizovat tento soubor `AGENTS.md`.
