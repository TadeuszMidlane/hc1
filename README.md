# Obszary życia w Japonii problematyczne dla nie-Japończyków. Studium oparte na społeczności r/japanlife

**Zespół:** Maksymilian Wojnarowski
**Zajęcia:** Nowa humanistyka, kulturoznawstwo, studia magisterskie
**Strona projektu:** https://github.com/TadeuszMidlane/hc1

> [!NOTE]
> **Na laboratorium:** instrukcje krok po kroku są w [podręczniku laboratorium](docs/podrecznik/README.md).
> Prezentacja z zajęć: [„Lalka” 1887–2026: projekt od podstaw](https://claude.ai/artifact/ThG9USc6EBTba2iqBGSgz8).
> Zgłoszenia projektów: [Issues w repozytorium szablonu](https://github.com/alblesniak/szablon-projektu/issues).

---

## Karta projektu

Wypełniajcie kartę na bieżąco. Pola 1–4 przygotowujecie na start, resztę uzupełniacie w trakcie pracy.

### 1. Zjawisko i pytanie badawcze
*O co pytam?*

Japonia jest w dużej mierze społeczeństwem homogenicznym. Nie-Japończycy stanowią ledwie 3.35% mieszkańców kraju (2025 rok), co wymusza na przyjezdnych integrację z lokalną społecznością - wszak wiele narodowości nie znajduje wystarczająco dużej grupy swoich, by stworzyć lokalną społeczność oderwaną od głównego nurtu kultury japońskiej (z wyjątkami np. Chińczyków i Koreańczyków). Analiza problemów, na które napotykają członkowie subreddita r/japanlife (zakresowo ograniczonego do cudzoziemców mieszkających w Japonii) może rzucić nieco światła na ten temat.

1. Jakie zasady, reguły i/lub niepisane elementy funkcjonowania w japońskim społeczeństwie są dziwne i/lub wymagające w oczach osób mieszkających, lecz nieurodzonych w Japonii?

### 2. Pojęcie lub teoria
*Co oświetli wynik?*

Ramowanie problemów wskazanych przez komentujących i próba wpisania ich w japoński dyskurs nad innością w obrębie granic Japonii.
[Np. horyzont oczekiwań, wspólnoty interpretacyjne, kapitał kulturowy, ramowanie, teoria adaptacji.]

### 3. Źródło tekstów
*Skąd, ile i czy wolno pobrać?*
Komentarze z r/japanlife w serwisie Reddit. 5 postów po 30 odnoszących się do tematu komentarzy z każdego postu.

Reddit zastrzega, iż conteent tworzony przez użytkowników należy do nich oraz - na prawach niewyłącznego użytku - do Reddita. Komentarze znajdują się jednak w szarej strefie: prowadzi się na ich podstawie analizy, gdyż nie do końca są one klasyfikowane jako content (termin odnosi się bardziej do tworów audiowizualnych oraz form tekstowych będących treścią posta)


Rozpoznanie źródła: w Czacie Copilota polecenie `/zrodlo`, potem [karta źródła](prompts/karta_zrodla_szablon.md) do sprawdzenia. Jak pobrać: [przepisy](docs/przepisy/README.md) (plik, API, YouTube, scraping).

| Źródło | Co z niego bierzemy | Ile tekstów | Regulamin / prawo sprawdzone? |
| https://www.reddit.com/r/japanlife/comments/twtw27/people_who_love_japan_what_do_you_think_is/ | komentarze | 30 | tak, opisane w 3.
| https://www.reddit.com/r/japanlife/comments/1p4xl41/did_i_make_a_mistake_moving_here_chasing_a_feeling/ | komentarze | 30 | tak, opisane w 3.
| https://www.reddit.com/r/japanlife/comments/1r3epeo/for_foreigners_who_moved_to_japan_what_advice_do/ | komentarze | 30 | tak, opisane w 3.
| https://www.reddit.com/r/japanlife/comments/18nfafo/petty_stupid_yet_irritating_thing_about_living_in/ | komentarze | 30 | tak, opisane w 3.
| https://www.reddit.com/r/japanlife/comments/11e0ifp/what_is_something_no_matter_how_hard_you_try_or/ | komentarze | 30 | tak, opisane w 3.

### 4. Jednostka analizy
*Cały tekst czy fragment?*

pojedynczy komentarz

### 5. Karta kodowa
*Pola, kategorie, definicje.*
# ciężko powiedzieć przed wstępną kategoryzacją komentarzy

| Pole | Wartości | Definicja |
|---|---|---|
| [np. blame] | [Wokulski / Izabela / obie strony / społeczeństwo / brak] | [komu tekst przypisuje winę] |
| evidence_quote | dosłowny cytat | fragment, na którym model oparł decyzję |

### 6. Walidacja
*Ile tekstów sprawdzę ręcznie?*

Po wylosowaniu przed model 50 komentarzy z pliku zawierającego surowe dane - ręczne kodowanie (kategoriami stworzonymi przez model) i porównanie z wynikami modelu.
[Np. losowa próba 50 tekstów kodowana ręcznie bez patrzenia na wynik modelu; procent zgodności i kappa Cohena.]

### 7. Wizualizacja
*Jaki wykres odpowie na pytanie?*

Wykres ilości komentarzy z danej kategorii (np. edukacja, opieka zdrowotna, normy społeczne)
[Jeden wykres, jedno pytanie.]

### 8. Analiza i porównania
*Z czym porównam? Co policzę zwykłym liczeniem słów?*

[Np. epoki, wersje, postaci; Korpusomat.]

### 9. Etyka i prawo
*Dane osobowe, prawa autorskie, wybór modelu.*

Nicki nie są istotne w tym projekcie, więc zostaną pominięte (w razie potrzeby osoby będą przytaczane w formie: 'komentujący')
[Np. pseudonimizacja nicków, krótkie cytaty na stronie, surowe dane poza repozytorium.]

### 10. Czego ten projekt nie powie?

Jako iż jest to analiza jednej społeczności internetowej, projekt nie stanowi kompletnej analizy zjawiska. Jest to jedynie eksploracja tematu, do którego kompletnego zbadania byłyby wymagane szeroko zakrojone badania np. ankietowe.
[Granice: kogo nie obejmują dane, czego nie widzi metoda.]

---

## Dziennik decyzji

Zapisujcie tu każdą decyzję, która wpływa na wynik: definicję sceny, sposób łączenia imion postaci, wersję modelu, datę pobrania danych.

| Data | Decyzja | Dlaczego |
|---|---|---|
| [rrrr-mm-dd] | [np. rozdział powieści liczymy jako jedną scenę] | [w powieści nie ma scen jak w scenariuszu] |

---

## Struktura repozytorium

```
README.md               karta projektu i dziennik decyzji (ten plik)
AGENTS.md               zasady pracy asystentów AI (Copilot, Codex, Claude); CLAUDE.md odsyła tutaj
notebooks/
  00_start.ipynb        test środowiska: biblioteki i klucz API
  01_pobranie.ipynb     pobranie tekstów i metadanych
  02_przetwarzanie      (dodacie sami) sieć, role, kodowanie przez LLM
  03_wizualizacja       (dodacie sami) wykresy i grafy
data/
  raw/                  surowe dane: NIE trafiają do repozytorium (.gitignore)
  processed/            tabele po pseudonimizacji i wyniki: publikujemy
prompts/                prompty, karta kodowa i karty źródeł w wersjach
docs/index.html         strona projektu (GitHub Pages)
docs/podrecznik/        podręcznik laboratorium: ćwiczenia krok po kroku
docs/przepisy/          przepisy na pobieranie danych: plik, API, YouTube, scraping
.github/skills/         polecenia /zrodlo, /pobierz, /koduj, /wykres, /wyjasnij (pliki SKILL.md)
.devcontainer/          przepis na środowisko Codespaces
requirements.txt        lista bibliotek Pythona
```

---

## Jak pracować

1. **Start:** zielony przycisk **Code** → zakładka **Codespaces** → **Create codespace on main**. Pierwsze uruchomienie trwa kilka minut, bo instalują się biblioteki.
2. **Powrót do pracy:** wchodzisz na [github.com/codespaces](https://github.com/codespaces) i otwierasz istniejący codespace. Nie zakładaj nowego za każdym razem.
3. **Zapis pracy:** ikona **Kontrola źródła** (*Source Control*) po lewej → opis zmiany → **Zatwierdź** (*Commit*) → **Synchronizuj zmiany** (*Sync Changes*). Zrzuty ekranu krok po kroku: [ćwiczenie 5](docs/podrecznik/05_commit_i_sync.md). Codespace to biurko, repozytorium to teczka: co nie zostało zapisane commitem i zsynchronizowane, nie istnieje w repozytorium.
4. **Praca w zespole:** przed pracą zrób **Sync**, żeby pobrać zmiany innych. Jeden plik edytuje naraz jedna osoba.
5. **Koniec pracy:** zatrzymaj codespace (lista na github.com/codespaces → **Stop codespace**). Sam zatrzyma się po 30 minutach bezczynności.

### Klucz API

Klucza nigdy nie wpisujemy do kodu ani do notatnika. Przy tworzeniu codespace GitHub może zapytać o sekrety `OPENAI_API_KEY` (model językowy) i `YOUTUBE_API_KEY` (tylko projekty z YouTube, [jak go założyć](docs/przepisy/02_youtube.md)). Można go też dodać później: **Settings → Secrets and variables → Codespaces → New repository secret**. Po dodaniu sekretu codespace trzeba uruchomić ponownie.

### Strona projektu

**Settings → Pages → Source: Deploy from a branch → Branch: main, folder /docs → Save.** Adres pojawi się po minucie lub dwóch. Stronę edytujecie w pliku `docs/index.html`.