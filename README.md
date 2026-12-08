# Wsparcie Dyspozytora Medycznego

Narzędzie wspomagające dyspozytora / ratownika medycznego podczas prowadzenia RKO.  
Działa **w 100% offline** — jeden plik HTML, zero zależności zewnętrznych.

---

## Szybki start — lokalnie (bez internetu)

1. Pobierz plik `index.html` z repozytorium (zielony przycisk **Code → Download ZIP**, a następnie rozpakuj, lub kliknij na plik i wybierz **Raw → Zapisz stronę**).
2. Otwórz `index.html` dwuklikiem — otworzy się bezpośrednio w przeglądarce (Chrome, Edge, Firefox).
3. Gotowe. Internet nie jest wymagany.

**Na pendrivie / dysku zewnętrznym:**  
Skopiuj plik `index.html` na nośnik. Otwórz dwuklikiem na dowolnym komputerze z przeglądarką.

---

## Klawisze domyślne

| Klawisz | Funkcja |
|---------|---------|
| `Spacja` | Start / stop stopera 10 s (ocena oddechu) |
| `Enter` | 1. naciśnięcie — start RKO; każde kolejne — defibrylacja (nr + godzina) |
| `/` | Zatwierdź wdrożenie AED (jednorazowo, z godziną) |
| `M` | Start / stop metronomu 120/min |
| `C` | Start / reset licznika cyklu RKO 2 min |
| `Esc` | Reset całej sesji (z potwierdzeniem) |
| `T` | Przełącz motyw jasny / ciemny |

Wszystkie klawisze można zmienić w **⚙ Ustawienia** (prawy górny róg).  
Ustawienia są zapisywane lokalnie w przeglądarce (localStorage).

---

## Funkcje

- **Stoper 10 s** — odlicza 0 → 10 s, wskaźnik paska postępu; Spacja: start, zatrzymanie, restart
- **RKO** — godzina rozpoczęcia + licznik czasu trwania sesji
- **AED** — stonowane wyróżnienie kafla, jednorazowy zapis godziny wdrożenia
- **Defibrylacja** — każde naciśnięcie Enter (po starcie RKO) dodaje wpis z numerem i godziną
- **Metronom 120/min** — dźwięk (Web Audio API) + puls wizualny, głośność regulowana w ustawieniach
- **Licznik cyklu 2 min** — odlicza 2:00 → 0:00, ostrzeżenie przy 20 s, komunikat po zakończeniu
- **Motywy** — ciemny (domyślny) i jasny, zapamiętywany między sesjami
- **Ustawienia klawiszy** — rebind dowolnej akcji, walidacja kolizji, przywracanie domyślnych

---

## Publikacja na GitHub Pages

1. Utwórz nowe repozytorium publiczne na [github.com](https://github.com).
2. Prześlij plik `index.html` i `README.md` do gałęzi `main`.
3. Przejdź do **Settings → Pages → Source** i wybierz gałąź `main`, katalog `/ (root)`.
4. Kliknij **Save** — po chwili strona będzie dostępna pod adresem:  
   `https://<twoja-nazwa>.github.io/<nazwa-repozytorium>/`
5. Na stronie GitHub repozytorium pojawi się link do pobrania pliku (`index.html` → **Raw** → Zapisz).

---

## Wymagania

- Nowoczesna przeglądarka: Chrome 90+, Edge 90+, Firefox 88+, Safari 14+
- **Dźwięk metronomu** wymaga interakcji użytkownika przed pierwszym uruchomieniem (standard przeglądarek) — pierwsze kliknięcie `M` zawsze zadziała

---

## Licencja

MIT — używaj i modyfikuj swobodnie.
