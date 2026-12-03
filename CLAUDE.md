# Foto ATM: instrukcje dla LLM (Claude Code i inne)

Przeczytaj to przed zmianami. Opis dla użytkownika jest w `README.md`, tu jest wiedza potrzebna do bezpiecznej pracy nad kodem.

## Czym jest projekt

PWA (aplikacja instalowana z przeglądarki) do dokumentacji fotograficznej bankomatów w terenie. Użytkownik importuje listę z Excela, robi zdjęcia przy pozycjach, dopisuje uwagi i stan znaków, a na końcu eksportuje ZIP ze zdjęciami oraz uzupełniony Excel.

- Czysty HTML, CSS i JavaScript, bez bundlera, bez frameworka, bez kroku budowania.
- Brak serwera. Wszystkie dane są w telefonie (IndexedDB i localStorage).
- Hosting: GitHub Pages, gałąź `main`, katalog główny. Adres: `https://kkolodziej15.github.io/foto-atm/`.
- Język interfejsu i komunikatów: polski. Zachowuj polskie znaki i ton („Zrób zdjęcie”, „Cofnij”).
- Użytkownik pracuje głównie na iPhonie (Safari, aplikacja z ekranu początkowego) i Androidzie (Chrome).

## Pliki

| Plik | Rola |
| --- | --- |
| `index.html` | cała aplikacja: HTML, CSS i JS w jednym pliku (~1700 linii). Skrypt jest jednym blokiem `<script>` na końcu. |
| `sw.js` | service worker: cache offline, aktualizacje. Zawiera numer cache `atm-foto-vN`. |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | instalacja na ekranie głównym |
| `lib/xlsx.full.min.js` | SheetJS 0.18.5 (czytanie Excela), ładowany leniwie przez `loadLib()` |
| `lib/jszip.min.js` | JSZip 3.10.1 (ZIP i edycja XLSX), ładowany leniwie |
| `przyklad-bankomaty.xlsx` | przykładowy plik |
| `atm-foto/` | STARA kopia pierwszej wersji (cache `v1`, inny motyw). Nie jest używana i nie opisuje obecnej aplikacji. Nie edytuj jej, można usunąć. |
| `.nojekyll` | wyłącza Jekyll na GitHub Pages |

README wspomina `.htaccess`, którego nie ma w repo (dotyczy tylko hostingu Apache).

## Zasady wydania (WAŻNE)

Każda zmiana w plikach aplikacji wymaga trzech rzeczy razem, inaczej telefony nie dostaną aktualizacji:

1. Podnieś numer cache w `sw.js`: `const CACHE = 'atm-foto-vN'` → `vN+1`.
2. Podnieś `APP_VERSION` na początku skryptu w `index.html` (np. `'1.12'` → `'1.13'`). Wersja pokazuje się w Ustawieniach.
3. Zaktualizuj w `README.md` zdanie o kolejnym numerze cache.

Potem commit i push na `main`. GitHub Pages publikuje po 1–2 minutach. Na telefonie użytkownik dotyka „Odśwież” na pasku nowej wersji albo „Wymuś aktualizację” w Ustawieniach.

Commity i push rób tylko, gdy użytkownik o to poprosi. Wiadomości commitów po polsku, w stylu „Wersja 1.12: krótki opis”.

## Test lokalny

```
python3 -m http.server 8765
```

Otwórz `http://localhost:8765`. Service worker i instalacja działają na localhost. Nie ma testów automatycznych. Sprawdzaj zmiany w przeglądarce, najlepiej w szerokości telefonu (375–390 px), również ze skrajnymi danymi (długie nazwy, 600 pozycji). Do testów logiki wygodnie wywoływać funkcje globalne z konsoli (np. `names()`, `buildXlsx()`, `doExport()`); wszystkie są w zasięgu globalnym. Po testach czyść dane: `indexedDB.deleteDatabase('atm-foto'); localStorage.clear()`.

## Model danych (IndexedDB `atm-foto`, wersja 3)

Magazyny:

- `lists` (klucz `id`): lista = jeden zaimportowany Excel. `{id, name, created, updated}`. Pierwsza (migrowana) ma `id: 'L1'`, nowe `'l' + czas`.
- `items` (klucz `id`): pozycja = jeden bankomat.
  - `id`: klucz techniczny. Dla nowych `listaId|numer`, dla starych (przed v1.12) sam numer. Do wyświetlania i nazw plików zawsze używaj `num(item)` (= `item.num ?? item.id`), nigdy `item.id`.
  - `list`: id listy, `num`: numer bankomatu, `order`, `info` (dodatkowe kolumny z Excela), `n` (liczba zdjęć), `d` (liczba zdjęć uszkodzeń).
  - `notes` (uwagi), `signs` `{1:{has,lit},2:..,3:..}` gdzie wartości to `'y'`, `'n'` lub `''`, `signNames` `{1..3}` (opisy znaków z Excela).
  - `seqs` `{pid: numer|null}`: ręczny numer w nazwie zdjęcia. `0` = „sam numer” bez końcówki, `null` = auto.
  - `del` `{pid:1}`: zdjęcia „usunięte miękko” (okno cofnięcia), kasowane trwale po ok. 8 s lub przy starcie przez `purgeDeleted()`.
- `photos` (klucz `pid`, autoIncrement; indeksy `byItem` po `itemId` i `byTs` po `ts`): `{pid, itemId, ts, dmg, blob, seq?}`. `dmg` to numer rodzaju uszkodzenia (0 = zwykłe).
- `meta` (klucz `k`): `xlsx:<listaId>` = `{buf (oryginalny plik jako ArrayBuffer), name, sheet, hdr, key, signCols}`. Potrzebne do eksportu Excela.

localStorage: `atmcfg` (ustawienia, obiekt `cfg`), `atmLast` (ostatnio otwarty widok, ważny 12 h), `atmInstallHidden`, `atmTutorialDone`.

Zasady, które łatwo złamać:

- **Nie przepisuj rekordu zdjęcia (`photos.put`) tylko po to, by zmienić metadane.** Na iOS ponowny zapis Blobu odczytanego z IndexedDB wywalał „Zapis przerwany”. Dlatego numer zdjęcia (`seqs`) i miękkie usunięcie (`del`) trzymamy w rekordzie pozycji. (Wyjątek istniejący w kodzie: `setPhotoDmg` przepisuje rekord; jeśli pojawią się błędy, przenieś to tak samo do `items`.)
- Zmiana schematu = nowa wersja bazy w `openDB()` (`onupgradeneeded` z `oldVersion`) plus ewentualna migracja w JS (wzór: `migrateLists()`). Nie usuwaj starych pól bez migracji, bo użytkownik ma realne zdjęcia w telefonie.
- `addPhoto`, `softDelete` itd. czytają i zapisują rekord pozycji świeżo z bazy, żeby nie nadpisać `notes`/`signs`/`seqs`. Rób tak samo.

## Widoki i nawigacja (hash)

- `#/` (pusty hash): ekran główny, lista list Excela (`#homeView`, `renderHome()`).
- `#/list/<id>`: lista pozycji jednej listy (`#listView`, `refreshList()`, `renderList()`): wyszukiwanie, filtr statusu, statystyki.
- `#/item/<klucz>`: ekran pozycji (`#itemView`, `showItem()`, `renderGrid()`): zdjęcia, uszkodzenie, numer w nazwie, uwagi i znaki.
- `route()` obsługuje `hashchange`, przełącza widoki, zapamiętuje pozycję przewijania listy i ostatni widok (`atmLast`, przywracany przy starcie).
- Przycisk wstecz: `history.back()`, gdy poprzedni hash to cel, w przeciwnym razie ustawia hash.
- Zmienne stanu: `items` (pozycje bieżącej listy, służą też do przycisków następna/poprzednia i gestu przesuwania), `curList`, `cur` (bieżąca pozycja), `lists`, `cfg`.

## Główne przepływy

**Import Excela** (`#xlsIn` → okno `#importDlg` → handler `close`): SheetJS czyta plik, użytkownik wskazuje arkusz, kolumnę z numerem, kolumny dodatkowe i kolumny znaków 1–3 oraz listę docelową (nowa lub aktualizacja). Pozycje o tym samym numerze są aktualizowane (zdjęcia zostają). Oryginalny plik trafia do `meta`.

**Nazwy plików** (`names(item, photos)`): `NUMER-01.jpg`, `NUMER-02.jpg`; uszkodzenie `NUMER-03-Klawiatura-1.jpg`; ręczny numer z listy; „sam numer” → `NUMER.jpg`. Auto pomija numery zajęte ręcznie, powtórzenia dostają `_2`. Używa `photoSeq()`, `dmgSlug()`, `safe()`.

**Zdjęcia** (`handleFiles`, `prep`): aparat lub galeria, zmniejszanie do `cfg.maxDim` przez canvas (równolegle po kilka, zapis do bazy po kolei), JPEG o jakości `cfg.quality`.

**Eksport ZIP** (`openExport`, `doExport(since, scope)`): zakres = wszystkie listy lub jedna. JSZip bez kompresji, podział na paczki wg rozmiaru, `manifest.csv` (kolumny: plik, folder, lista, numer_glowny, …). Opcja „Numery” wrzuca zdjęcia „sam numer” do osobnego folderu. Przy wielu listach każda ma własny folder. Na iOS paczki idą przez Web Share (`useShare`, `shareStep`).

**Eksport Excela** (`buildXlsx(listId)`): bierze oryginalny `.xlsx` z `meta`, edytuje XML arkusza bezpośrednio (JSZip + DOMParser), żeby zachować formatowanie (SheetJS w wersji community tego nie potrafi). Dopisuje kolumnę „Uwagi (apka)”; znak z `has==='n'` czyści komórkę; znak z `lit==='n'` dostaje żółte tło (nowy styl w `styles.xml`). Działa tylko dla `.xlsx`.

**Usuwanie**: listę usuwa `deleteList()` (pozycje, zdjęcia, `meta`), poprzedzone potwierdzeniem (wpisanie USUŃ, gdy są zdjęcia). Zdjęcie: `softDelete` + `undoDelete` + `purgeDeleted`.

**Aktualizacje PWA**: `sw.js` cache-first z `ignoreSearch`; nowa wersja czeka (`waiting`), aplikacja pokazuje pasek „Odśwież”, który wysyła `skip`. „Wymuś aktualizację” w Ustawieniach wyrejestrowuje SW i czyści cache `atm-foto-*` (dane w IndexedDB zostają).

## Styl i konwencje kodu

- Jeden plik, bez modułów. Nowe funkcje obok powiązanych, nazwy krótkie, komentarze po polsku tylko tam, gdzie powód nie jest oczywisty.
- Selektory skrótem `$('#id')`, ucieczka HTML przez `esc()`. Nie wstawiaj danych użytkownika do `innerHTML` bez `esc()`.
- Wygląd: zmienne CSS w `:root` (jasny i ciemny motyw przez `prefers-color-scheme`). Nie zmieniaj ogólnego wyglądu bez prośby użytkownika.
- Mobile first: cele dotykowe min. ok. 44 px, `overflow-wrap:anywhere` dla długich tekstów, `env(safe-area-inset-*)` dla okien i pasków (iPhone).
- Okna to `<dialog>`; każde `form.dlg` dostaje automatycznie krzyżyk zamykania.

## Znane ograniczenia i pułapki

- Brak testów automatycznych; weryfikuj ręcznie w przeglądarce.
- Eksport Excela wymaga ponownego importu pliku po zmianie z wersji sprzed 1.6 (brak zapisanego oryginału).
- `atm-foto/` to martwy kod (patrz wyżej).
- Cache service workera jest agresywny: bez podbicia `CACHE` zmiany nie dotrą do telefonów.
- Dane są tylko na telefonie; usunięcie aplikacji lub danych przeglądarki kasuje zdjęcia. Nie zmieniaj tego bez zgody użytkownika (to ważna zasada projektu: brak serwera i kont).
