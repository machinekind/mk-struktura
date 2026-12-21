# Kto co robi w Machinekind

Repo trzyma aktualną strukturę Machinekind: kto za co odpowiada i jakie inicjatywy trwają. Strona `index.html` wczytuje dane z plików JSON i jest publikowana przez GitHub Pages. Rozmawiaj po polsku.

## Gdzie co jest

- `sekcje/<sekcja>.json`: jeden plik na dział lub projekt. Uzupełnia go szef sekcji.
- `zarzad.json`: skład zarządu.
- `index.html`: wygląd strony i lista plików sekcji (`PLIKI`).

## Uzupełnianie sekcji

1. Zrób `git pull`. Ustal, kim jest rozmówca i która sekcja jest jego. Jeśli to niejasne, zapytaj.
2. Przeczytaj plik tej sekcji i zapytaj po kolei o to, czego brakuje: czym się zajmuje, kto w niej jest, jakie inicjatywy trwają, czego potrzebuje.
3. Zmień tylko plik tej sekcji. Zmiana w cudzej sekcji, w zarządzie albo zmiana szefa wymaga zgody tej osoby lub Grzegorza Piotrowskiego.
4. Wpisuj tylko to, co powiedział rozmówca. Gdy czegoś nie wiadomo, zostaw `null` albo `[]`. Nie zgaduj nazwisk, terminów ani statusów.
5. Ustaw `uzupelnione` na dzisiejszą datę.
6. Sprawdź, czy plik to poprawny JSON (np. `python3 -m json.tool sekcje/software.json`), pokaż zmiany i po zgodzie rozmówcy zrób commit i push na `main`.

## Pola

| Pole | Co wpisać |
| --- | --- |
| `typ` | `podstawa`, `dzial` albo `projekt` |
| `szef`, `rola`, `zastepca`, `opiekun_naukowy` | imię i nazwisko (w `rola` nazwa funkcji) albo `null` |
| `zespol` | lista osób, imię i nazwisko |
| `z_czym_przyjsc` | jedno lub dwa zdania: z jaką sprawą iść do tej sekcji |
| `podzespoly` | mniejsze zespoły lub podprojekty; te same pola osób, `opis` i `status`; opcjonalnie własne `inicjatywy`, `czego_potrzebujemy` i `doradcy`. Każdy ma swoją podstronę |
| `wspolpraca` | opcjonalnie: osoby, które działają razem z szefem, ale nie są jego zespołem |
| `doradcy` | opcjonalnie, w podzespole lub sekcji: osoby, które doradzają, ale nie należą do zespołu |
| `inicjatywy` | lista: `nazwa`, `prowadzi`, `status`, `nastepny_krok`, `termin` |
| `czego_potrzebujemy` | lista krótkich haseł, np. osoba od elektroniki |
| `do_ustalenia` | otwarte pytanie; ramka sekcji na mapie jest wtedy przerywana |
| `uzupelnione` | data ostatniego przeglądu, `RRRR-MM-DD` |

Statusy: `startuje`, `w toku`, `wstrzymane`, `gotowe`. Terminy: `RRRR-MM-DD`. Wszystkie pola muszą zostać w pliku.

Nowa sekcja: skopiuj istniejący plik, zmień treść i dopisz jego nazwę do `PLIKI` w `index.html`.

## Słownictwo i poufność

- Piszemy „community”, nigdy „kolektyw”.
- Bez nazw klientów, kwot, finansowania startupów i innych informacji poufnych. Repo jest publiczne: nie wpisuj telefonów, prywatnych maili ani niczego, czego nie pokazał(a)byś obcej osobie.

## Podgląd

`python3 -m http.server 8000`, potem http://localhost:8000. Otwarcie pliku bezpośrednio z dysku nie wczyta danych.

## Publikacja

Strona: https://machinekind.github.io/mk-struktura/

GitHub Pages publikuje gałąź `main`. Po pushu strona odświeża się sama, zwykle w ciągu minuty lub dwóch. Repo i strona są publiczne, więc każdy push widzi cały internet.
