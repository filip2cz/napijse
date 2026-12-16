# Popis projektu pro AI agenty

## Povinnost aktualizace

Tento soubor `AGENTS.md` je povinnou dokumentací projektu. AI agent musí tento soubor aktualizovat při **každé změně projektu**, která ovlivní soubory, chování, strukturu, závislosti nebo způsob spuštění. Aktualizace musí popisovat nové nebo upravené části co nejpřesněji. Pokud se mění pouze nerelevantní pracovní soubor, lze dokumentaci ponechat nezměněnou, ale agent má ověřit, že její obsah stále odpovídá projektu.

## Účel projektu

Jednostránková webová aplikace náhodně vybere jeden řádek ze souboru `qr.txt`, aktualizuje unix timestamp obsažený před značkou `:CS` a pomocí QR kódu zobrazí výsledný text. QR kód se obnovuje každé 2 sekundy.

## Současná struktura

- `index.html` — hlavní stránka aplikace. Obsahuje HTML, minimum vlastního CSS, aplikační JavaScript a registruje service worker.
- `qr.txt` — zdroj dat. Jeden řádek představuje jeden vstupní obsah QR kódu.
- `qrcode.min.js` — lokální kopie knihovny qrcodejs používaná pro generování QR kódů i bez připojení.
- `bootstrap.min.css` — lokální distribuční CSS Bootstrapu 5.3.9, používané pro rozvržení a komponentní styly; umožňuje stejný vzhled offline.
- `manifest.webmanifest` — název, ikony, barvy a nastavení instalovatelné PWA.
- `service-worker.js` — ukládá aplikační prostředí a poslední dostupnou kopii `qr.txt` do Cache Storage.
- `icons/icon-192.png`, `icons/icon-512.png` — ikony PWA v požadovaných velikostech.
- `AGENTS.md` — dokumentace projektu pro AI agenty.

## PWA a offline režim

- Aplikace je instalovatelná PWA při spuštění přes HTTPS nebo na `localhost`; otevření přes `file://` service workery nepodporuje.
- Manifest nastavuje samostatné zobrazení aplikace, název i krátký název `Napij se` a ikony 192 × 192 a 512 × 512. Stejný název je uveden také v titulku stránky a metadatech `application-name` a `apple-mobile-web-app-title`.
- Po instalaci service worker uloží HTML, manifest, lokální QR knihovnu, Bootstrap CSS, ikony a `qr.txt` do Cache Storage.
- Navigace zkusí nejprve síť a při nedostupnosti použije uloženou stránku. Ostatní soubory aplikace se obsluhují z cache, pokud jsou dostupné.
- Načtení `qr.txt` zkusí nejprve síť, aby se při připojení používaly aktuální řádky; při offline režimu použije naposledy uložený soubor. Při prvním otevření bez sítě nemusí být data v cache, v takovém případě zůstává k dispozici `embeddedLines`.
- Tlačítko instalace se zobrazí pouze tehdy, když prohlížeč vydá událost `beforeinstallprompt`.
- Při změně seznamu souborů v přednačítací cache je nutné upravit `APP_SHELL` v `service-worker.js`. Verzi `CACHE_NAME` zvyšte při změně strategie nebo při potřebě jednorázově obnovit uloženou cache; aktivace nové verze smaže staré cache `napijse-pwa-*`.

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
2. Pokud je v URL zadán parametr `line` (případně alias `radek`) s 1-based číslem řádku (např. `?line=2`), vybere se odpovídající řádek ze seznamu. Jinak se při inicializaci náhodně zvolí jeden řádek. Vybraný zdrojový řádek se vždy zobrazí uvnitř rozbalovátka `DEBUG` v `#source-line`.
3. Funkce `replaceTimestamp(line)`:
   - najde poslední výskyt `:CS`,
   - vezme prefix před `:CS`,
   - nahradí poslední číselnou část po dvojtečce aktuálním unix timestampem,
   - ponechá vše od `:CS` dál stejné.
4. Výsledný text se předá knihovně QRCode.
5. QR kód se znovu vygeneruje pomocí `setInterval(generateQr, 2000)`.
6. Aktuální timestamp se zobrazuje pod QR kódem uvnitř zavřeného rozbalovacího prvku `DEBUG`.
7. Tlačítko `QR kód je již vyčerpán` volá `location.reload()` a tím spustí novou inicializaci (při použití parametru v URL zachová zvolený řádek, jinak vybere náhodný).

## Implementace v index.html

### HTML

- Jazyk stránky je nastaven na češtinu: `<html lang="cs">`.
- Název aplikace je `Napij se` v titulku stránky i metadatech pro instalaci.
- Hlavní obsah je sloupcový `<main>` obsahující kontejner `#qr`, zavřené rozbalovátko `#debug` se souhrnem `DEBUG`, hodnotou timestampu v `#timestamp` a vybraným zdrojovým řádkem v `#source-line`, stavovou zprávu `#status` a skupinu `#actions`.
- Rozbalovátko `#debug` obsahuje formulář `#line-form` s číselným polem `#line-param` pro volbu 1-based řádku; hodnota `0` odstraní parametry `line` a `radek` z URL a obnoví náhodný výběr, zatímco kladná hodnota nastaví parametr `line` a obnoví stránku.
- `#qr` je role `img` a obklopuje vygenerovaný `<canvas>` nebo `<img>` vytvářený knihovnou.
- Prvek `#source-line` zobrazuje vybraný zdrojový řádek uvnitř `#debug` bez ohledu na to, zda byl vybrán parametrem URL, nebo náhodně.
- Ve skupině `#actions` je volitelné tlačítko `#install` bezprostředně nad tlačítkem `#renew` s textem `QR kód je již vyčerpán?`.
- Ve spodní části stránky je `<footer>` s vysvětlujícím textem `Proč? Protože mi přijde utopické, abych si na využití pítka musel stahovat aplikaci a registrovat se.`.

### CSS a Bootstrap

- Rozvržení, pozadí, typografie, mezery, tlačítka a stavové barvy používají utility Bootstrapu 5.3.9.
- Bootstrap CSS je uložen lokálně v `bootstrap.min.css`; nepoužívá se CDN ani Bootstrap JavaScript. Při aktualizaci verze stáhnout odpovídající oficiální distribuci a ověřit, že cesta i verze v této dokumentaci souhlasí.
- Vlastní CSS v `index.html` nastavuje minimální výšku stránky podle malého viewportu (`100svh` s fallbackem `100vh`); `<body>` proto nepoužívá Bootstrap `.min-vh-100`, která by pravidlem `!important` toto nastavení přebila. QR kontejner má responzivní rozměr podle šířky i výšky mobilního displeje (nejméně 160 px), QR výstup je centrovaný a jeho plátno/obrázek je omezené na šířku kontejneru; kontejner má také `touch-action: none`. Na nízkých mobilních displejích se tak patička vejde bez nutnosti posouvání stránky.
- Skupina `#actions` se zarovnává dolů pomocí Bootstrap flex utility při dostatečné výšce stránky; patička je u spodního okraje.
- Tlačítko `#renew` používá Bootstrap `.btn`, `.btn-dark`, `.rounded-pill` a další utility; zachovává fokus klávesové navigace.
- Prvek `#source-line` používá Bootstrap utility pro neproporcionální písmo, zalamování a poloprůhledné bílé pozadí.
- Chybové zprávy používají Bootstrap třídu `.text-danger`.

### JavaScript

- `embeddedLines` obsahuje zálohu aktuálních řádků ze `qr.txt`, aby stránka fungovala i při přímém otevření souboru přes `file://`.
- `replaceTimestamp(line)` ověřuje přítomnost `:CS` a existenci timestampu před touto značkou.
- `generateQr()`:
  - aktualizuje obsah,
  - odstraní předchozí QR výsledek pomocí `replaceChildren()`,
  - vytvoří nový `QRCode`,
  - nastaví korekční úroveň `M`,
  - aktualizuje hodnotu timestampu uvnitř rozbalovátka `DEBUG`; stavovou zprávu ponechává pro chyby.
- `loadLinesFromFile()` vždy načte aktuální `qr.txt` pomocí `fetch` (na HTTP(S) navíc s cache-busting parametrem `_`) a rozdělí jej na neprázdné řádky.
- `initialize()` se pokusí načíst řádky přímo ze souboru `qr.txt` přes `loadLinesFromFile()`; pouze pokud přímé načtení selže v režimu `file://`, použije záložní pole `embeddedLines` (a při chybějícím řádku v takovém případě upozorní na omezení `file://`). Zkontroluje URL parametry `line` / `radek` (1-based index řádku); při platné hodnotě nastaví `selectedLine` na zvolený řádek, jinak zvolí náhodný řádek. Vybraný zdrojový řádek vždy vloží do `#source-line` uvnitř rozbalovátka `DEBUG`; při neplatné hodnotě vypíše chybu.
- Odeslání `#line-form` ověřuje celé číslo v rozsahu 0 až počet načtených řádků. Kladné číslo uloží jako parametr `line`; nula odstraní `line` i `radek`, čímž po načtení vyvolá náhodný výběr.
- Náhodný řádek se zvolí pouze jednou při inicializaci (pokud není zadán parametr v URL).
- Interval zůstává stejný pro celý běh stránky.
- Element `renewButton` je propojen událostí `click` s obsluhou `location.reload()`.

## Knihovna pro QR kódy

JavaScriptová knihovna `qrcodejs` je uložena lokálně v `qrcode.min.js` (verze 1.0.0, původní distribuce):

```text
https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js
```

Lokální kopie umožňuje vykreslit QR kód bez připojení k síti. Projekt nepoužívá Node.js, balíčkový build ani jiný kompilovaný aplikační JavaScript.

Styly Bootstrapu 5.3.9 jsou uloženy lokálně v `bootstrap.min.css` z oficiální distribuce. Díky tomu aplikace nepřidává běhový požadavek na síť ani pro styly a service worker je může přednačíst.

## Spuštění

- Doporučený způsob: spustit adresář přes jednoduchý statický HTTP server, například `python3 -m http.server 4173`.
- Pro instalaci PWA a service worker použít HTTPS nebo `localhost`; například `http://localhost:4173` je prohlížeči povolená zabezpečená lokální adresa.
- Aplikace se vždy nejprve pokusí načíst aktuální `qr.txt` přímo.
- Pokud je `index.html` otevřen přímo přes `file://` a prohlížeč zablokuje čtení `qr.txt`, použije se vestavěná záloha `embeddedLines`.
- Po prvním úspěšném načtení přes síť lze aplikaci otevřít a používat offline díky service workeru, lokálnímu Bootstrap CSS a lokální knihovně QR kódů.

## Pravidla pro další úpravy

- Zachovat veškerou logiku čistě v `index.html`, pokud není uživatel výslovně požádán o jinou architekturu.
- Nepřidávat Node.js ani build systém bez výslovné potřeby.
- Zachovat náhodný výběr řádku pouze jednou za načtení stránky.
- Zachovat aktualizaci timestampu a QR kódu každé 2 sekundy.
- Udržet ostatní části řádku a pořadí původních dat nezměněné.
- Při změně obsahu `qr.txt` aktualizovat i pole `embeddedLines` v `index.html`.
- Udržovat `manifest.webmanifest`, odkazy v `index.html`, seznam `APP_SHELL` v `service-worker.js` a skutečné ikony ve vzájemném souladu.
- Při úpravě externích statických souborů aplikace udržovat `APP_SHELL` v `service-worker.js`; Bootstrap CSS musí zůstat lokální, aby offline vzhled fungoval.
- Při každé změně projektu aktualizovat tento soubor `AGENTS.md`.
