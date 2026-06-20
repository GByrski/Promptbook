# HANDOVER — Promptbook (Umiejętności Jutra AI 3.0)

> Czytaj to w całości przed dotknięciem kodu. To brief do kontynuacji projektu w
> Claude Cowork, docelowo na Opus 4.8. Nie zaczynaj od zera — V1 jest gotowe,
> zweryfikowane i ma działać dalej bez zmian, jeśli nie powiesz inaczej.

## 0. Cel projektu (jedna linia)

Darmowa, statyczna appka web (1 plik, zero backendu, zero instalacji) — użytkownik
w kilku kliknięciach dostaje framework copywriterski + gotowy do skopiowania
prompt. Hostowana za 0 zł na GitHub Pages. Cel biznesowy: podziękowanie za kurs
"Umiejętności Jutra AI 3.0" (Google × SGH), publikacja na LinkedIn jako darmowe
narzędzie.

## 1. Stan na teraz

- **V1 jest zbudowane, działa, czeka na test na telefonie przed publikacją.**
- 10 kart frameworków z modułu Content/Copy (kurs Tydzień 2.1, prowadzący: Paweł
  Tkaczyk): Persona/Insight, SPICE, PAS, FAB, FFAB, AIDA, Storytelling "O nas",
  Archetypy/redakcja, Kwiat Lotosu, DELTA.
- Architektura: jeden plik `index.html`, vanilla JS, dane frameworków zaszyte
  inline w tablicy `CARDS`. Brak buildu, brak npm, brak frameworka JS.
- Fonty: Google Fonts (Fraunces / Work Sans / IBM Plex Mono) z degradacją do
  fontów systemowych offline.
- Deploy: commit `index.html` jako root pliku w repo GitHub → Settings → Pages →
  branch `main`, folder `/ (root)`.
- **Nie zrobione jeszcze:** test na realnym telefonie (responsywność), ewentualna
  personalizacja stopki (imię/link autora).

## 2. Pliki w tym pakiecie

| Plik | Co to jest | Co z tym zrobić |
|---|---|---|
| `index.html` | **Działający V1.** Single-file app, gotowy do deployu bez zmian. | Nie przepisuj od zera. Rozszerzaj. |
| `content-frameworks-v1.json` | Czysty wyciąg tablicy `CARDS` z `index.html`, do referencji/diffowania. | Tylko dokumentacja — żywe dane są inline w HTML. Jeśli refaktoryzujesz do dwóch modów (patrz pkt 4), to ten plik staje się źródłem prawdy i trzeba wygenerować z niego inline-array na nowo. |
| `sales-frameworks-v2-draft.json` | **Gotowe dane na V2** — 7 kart sprzedażowych (BANT, MEDDIC, VPC, SPIN, LAER, follow-up, BATNA/ZOPA), w identycznej strukturze co V1. Już napisane, już sparafrazowane (nie kopiowane z notatek), gotowe do wklejenia. | To jest właściwie 80% pracy nad V2. Zobacz pkt 4 jak to wpleść. |
| `source-notes-sales-module-excerpt.md` | Surowy wycinek notatek użytkownika z kursu (moduł sprzedaży, lekcje 4.4.1–4.4.10) — **tylko jako kontekst/źródło**, na wypadek gdybyś chciał coś zweryfikować lub doprecyzować. | Nie cytuj tego 1:1 w appce. Frameworki w `-v2-draft.json` są już przeredagowane na potrzeby promptów — to jest to, co ma trafić do kodu, nie ten plik. |

## 3. Decyzje już podjęte — nie renegocjuj bez wyraźnego powodu

Te decyzje padły po świadomej analizie tradeoffów z użytkownikiem. Jeśli chcesz
je zmienić, zapytaj najpierw, nie zmieniaj po cichu.

1. **Zakres V1 = tylko Content/Copy.** Sprzedaż to V2, świadomie odłożone (nie
   pomyłka, nie zapomniane).
2. **Format = appka web, nie Obsidian vault.** Powód: zero friction na LinkedIn —
   nikt nie instaluje Obsidiana, żeby zobaczyć post.
3. **Brak backendu, brak buildu.** Powód: appka ma żyć za darmo wiecznie, bez
   utrzymania. Jeśli V2 wymaga frameworka JS/buildu — przemyśl to dwa razy, to
   podnosi koszt utrzymania, którego cały projekt miał uniknąć.
4. **Jedna karta = jeden framework.** Nie łącz np. BANT+MEDDIC w jedną kartę z
   dwoma zakładkami — wzorzec z V1 to 1:1, trzymaj się go w V2 dla konsystencji.
5. **Estetyka = "kartoteka/karta katalogowa".** Ciemny atramentowy granat
   (`--ink: #1B1F2A`) + kremowy papier (`--paper: #F4EFE3`) + mosiądz
   (`--amber: #C9882E`) + drugi akcent teal (`--teal: #3E6B66`, zarezerwowany na
   odznakę/aktywację moda Sprzedaż). Pełne tokeny w `:root` na początku `<style>`
   w `index.html`. **Nie zmieniaj palety/typografii dla V2** — V2 ma wyglądać
   jak naturalna kontynuacja V1, nie redesign. Sygnatura wizualna (numerowana
   zakładka + "dziurki" jak w segregatorze) ma się powtórzyć w nowych kartach.
6. **Atrybucja jest obowiązkowa.** Frameworki DELTA, SPICE, F.R.A.M.E. to
   autorskie modele Pawła Tkaczyka i Przemka Modrzewskiego z konkretnego
   programu (Google × SGH), nie ogólnodostępna wiedza jak AIDA czy SPIN. Stopka
   z kredytami musi zostać — nie usuwaj, nie ściszaj.

## 4. Jak wpleść V2 (Sprzedaż) — rekomendowana architektura

Obecnie `index.html` ma jedną płaską tablicę `CARDS` i jeden ekran z gridem.
Żeby dodać drugi mod bez rozjeżdżania kodu:

1. Zmień `var CARDS = [...]` na dwa zbiory: `CARDS_CONTENT` (to, co już jest) i
   `CARDS_SALES` (wklej z `sales-frameworks-v2-draft.json`).
2. Odznaka `<div class="badge-future">Sprzedaż — wkrótce</div>` w topbarze ma już
   gotowy styl (`--teal`) — zamień ją na klikalny przełącznik dwóch modów
   (Content / Sprzedaż), zamiast statycznej etykiety.
3. Renderuj grid na podstawie aktywnego moda; reszta logiki (`showResult`,
   `copyPrompt`, ekran wyniku) jest moda-agnostyczna i nie wymaga zmian.
4. Numeracja tagów w `sales-frameworks-v2-draft.json` zaczyna się od `10`, żeby
   nie kolidować z `00–09` z V1 — zostaw to tak, nawet jeśli w UI każdy mod
   numerujesz od nowa wizualnie.
5. Nie dotykaj CSS tokenów. Jedyna nowa reguła, jakiej możesz potrzebować, to
   styl aktywnego/nieaktywnego przełącznika moda — użyj już istniejących
   zmiennych (`--amber` dla aktywnego, `--teal` dla drugiego moda).

## 5. Otwarte pytania — zapytaj użytkownika, nie zgaduj

- Czy stopka ma zawierać jego imię/link do LinkedIn, czy zostaje neutralna?
- Czy V2 (Sprzedaż) wchodzi w tym samym repo/linku, czy jako osobny adres?
- Nazwa repo / finalny URL do appki (potrzebne, jeśli chcesz coś podlinkować
  wewnątrz appki, np. link do posta na LinkedIn albo do profilu autora).

## 6. Czego NIE robić

- Nie dodawaj frameworków spoza zatwierdzonego zakresu (dane/SQL, automatyzacje
  n8n/Make, change management/ADKAR) bez wyraźnej prośby — to inne audytorium,
  świadomie wycięte z tego narzędzia.
- Nie wprowadzaj build stepu (Vite/webpack/npm) dla V2, jeśli da się to zrobić
  vanilla — to złamie założenie "zero utrzymania, zero kosztu".
- Nie cytuj `source-notes-sales-module-excerpt.md` słowo w słowo w UI — to surowe
  notatki z kursu, mają służyć tylko jako kontekst weryfikacyjny.

## 7. Deploy (przypomnienie)

1. Nowe/istniejące repo na GitHub (publiczne).
2. `index.html` w roocie repo.
3. Settings → Pages → Source: branch `main`, folder `/ (root)` → Save.
4. Link: `https://<login>.github.io/<repo>/`.
