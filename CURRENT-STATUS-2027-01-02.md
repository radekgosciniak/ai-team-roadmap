# Stan · 2.01.2027 · runda 3

Koordynator rundy 3 (sesja Claude). Stan na wieczór 2.01.2027; obejmuje prace od publikacji stanu z 1.01.2027. Bez działań natywnych, TPM, P10 i logowań. 36 znanych awarii `provider_accounts::recovery` raportowane osobno (nie ukryte, nie nowe). AUTH-NQ-A–H pozostają zamknięte. Poprzedni stan: [CURRENT-STATUS-2027-01-01](CURRENT-STATUS-2027-01-01.md).

**Znaczenie statusów:** „na main” oznacza scalony PR. „Przyjęte” oznacza pozytywną niezależną recenzję na gałęzi, która **nie jest jeszcze scalona**. Functional MVP **NIE JEST PRZYJĘTY**.

**W skrócie:** PKG-W/A S0–S9 są na main. PKG-F jest połączony z nimi lokalnie i czeka na ostatnią poprawkę skanerów. PKG-W-GIT-01 jest napisany i przyjęty w recenzji, trwa jego kwalifikacja na dwóch wersjach Git.

## Na main od ostatniej aktualizacji

`main` = `c755ae4`. Każde scalenie za zgodą operatora.

| PR | Zakres | Merge |
|---|---|---|
| [#113](https://github.com/radekgosciniak/AI-Development-Team/pull/113) | PKG-W/A S0–S8 | `902a243` |
| [#114](https://github.com/radekgosciniak/AI-Development-Team/pull/114) | PKG-W/A S9 | `ba055f0` |
| [#115](https://github.com/radekgosciniak/AI-Development-Team/pull/115) | PKG-W-GIT-RUN-01: błąd odczytu lub zapisu danych procesu Git kończy operację błędem, a nie niepełnym wynikiem | `c755ae4` |

**FULL dla PR #115 (2.01.2027):** 2046 zaliczonych, 67 niezaliczonych, 9 pominiętych. Niezaliczone to 36 znanych `recovery` i 31 BLOCKED z powodu braku testowego PKI. **0 nowych regresji.**

Przeszkoda z 1.01 (FAST 640/641) jest zamknięta: maszyna testowa pracuje na Git 2.54.0, na którym duże pliki mieszczą się w limicie czasu.

## W toku

| Pakiet | Stan | Co zostało |
|---|---|---|
| DECYZJA-60 (B) i DECYZJA-65, skanery testowe | Poprawka FIX-09 zacommitowana lokalnie; zmiany istniejących testów zatwierdził operator. Poprzednia recenzja Codexa: CHANGES REQUIRED 0/2/0 | końcowe FAST i INTEGRATION, recenzja delta |
| PKG-F F0–F7, F-HOST-U, F-SUP | Połączony lokalnie z PKG-W/A S0–S9; FAST i INTEGRATION 1244/0/1, testy okna 15/0/4 | dołączenie skanerów i poprawki PKG-F-CLOCK-01, FULL, zgoda na PR i scalenie |
| PKG-W-GIT-01 (DECYZJA-61, 62, 64) | Kod **przyjęty** przez Codexa 0/0/0, niescalony. Kwalifikacja G4 w toku | patrz niżej |
| PKG-U U3, część niezależna | **Przyjęta**, niescalona | FULL, PR |

### PKG-W-GIT-01 · kwalifikacja G4

| Git | Wynik działania |
|---|---|
| 2.54.0 (używany) | FAST i INTEGRATION zaliczone |
| 2.56.1.2 (próbny, osobna kopia) | **jeszcze niezakwalifikowany** |

* **Limit procesów dla `fetch`:** nowszy Git potrzebuje o jeden proces więcej. Przy limicie 5 pobranie repozytorium z 300 plikami nie udało się w żadnej z 460 prób, przy limicie 6 udało się w 230 z 230. Operator zatwierdził zmianę 5 → 6 (granica 8 bez zmian). Kod i nowy test przygotowane, testy i recenzja przed nami.
* **Duże pliki, Git 2.56.1.2, limit 120 s:** 1023 × 1 MiB: 61 s; 2047 × 512 KiB: 64 s (po jednym przebiegu).
* **Przypadek nierozstrzygnięty:** 19 000 × 1 KiB i 9 × 92 MiB przekracza limit (135 i 138 s). Trwa porównanie z wcześniejszą wersją kodu i z Git 2.54, które pokaże, czy to nowy problem. Potem decyzja operatora.

## Decyzje od PR #11

Wszystkie zatwierdził operator. Opis: [PKG-W/A · decyzje bez numeru D-MVP](PKG-W-A-MVP-DECISIONS-2026-12-19.md).

| Rejestr | Temat |
|---|---|
| DECYZJA-63 (a) | dwa pomocniki testowe PKG-W/A dostosowane do PKG-F; wykonane przy łączeniu |
| DECYZJA-64 | PKG-W-GIT-01 według specyfikacji SPEC-01-FIX-03 |
| DECYZJA-65 | skanery sprawdzają identyfikatory także w plikach uznanych za testowe; z późniejszymi zgodami na wskazane zmiany testów |
| DECYZJA-66 | pięć pomysłów z zewnętrznych repozytoriów w planie F8, REV-05, U4–U6 i PKG-E2E |
| 2.01.2027 | limit procesów `fetch` i `bundle` 5 → 6 (zmienia DECYZJĘ-23, O-1) |

## Kolejność prac

1. **Skanery** (DECYZJA-60 i 65): końcowe testy i recenzja.
2. **PKG-F:** dołączenie skanerów i poprawki PKG-F-CLOCK-01, FULL, zgoda na PR i scalenie.
3. **PKG-W-GIT-01:** limit procesów, koniec G4, recenzja, FULL, PR.
4. **PKG-U U3, część niezależna:** FULL, PR. Potem okablowanie U3 i U4–U6.
5. **PKG-F F3b, F8 i REV-05**, następnie PKG-E2E.

## Droga do Functional MVP

Ścieżka krytyczna **bez zmian**: PKG-Q → PKG-W/A → PKG-F → PKG-U → PKG-E2E → akceptacja.

| # | Krok (13.12) | Stan 2.01.2027 |
|---|---|---|
| 1 | PKG-Q | **Gotowe** w zakresie syntetycznym. Prawdziwy Stage C wymaga osobnej autoryzacji. |
| 2–3 | PKG-W i PKG-A | **S0–S9 na main** (syntetycznie). Został pakiet PKG-W-GIT-01. [D-MVP-34](PKG-W-A-MVP-DECISIONS-2026-12-19.md) obowiązuje: brak realnej ścieżki zapisu. |
| 4 | PKG-F | **F0–F7, F-HOST-U i F-SUP przyjęte, niescalone.** Zostały F3b (już możliwe, S8 jest na main), F8 i REV-05. |
| 5 | PKG-U | **U1, U1a i U2 na main; część niezależna U3 przyjęta, niescalona.** Zostały okablowanie U3 (po scaleniu PKG-F), U4, U5 i U6. |
| 6 | PKG-E2E | TODO. Warunki wstępne bez zmian: realne QA (D-MVP-71), REV-05, zakwalifikowany dostawca dla 3 ról (D-MVP-92), `CC-PROJECT-DEFAULTS/2` (D-MVP-89). |
| 7 | Akceptacja MVP | TODO. |
| 8 | Pilot Verstano | TODO; dopiero po akceptacji MVP. |

**Ścieżki B3.1 / Trust Broker.** Bez zmian: PS-2 i S-6 zaparkowane, wznowienie tylko osobną decyzją.

## Zewnętrzne repozytoria: pięć pomysłów w planie (DECYZJA-66)

Porównanie z AionCore, AionUi i Agenting OS w przypiętych wersjach z [mapy repozytoriów](EXTERNAL-REPOSITORIES-ADOPTION-MAP.md) jest zakończone (czytanie źródeł, bez uruchamiania). Operator zatwierdził dopisanie pięciu pomysłów do planu. Bierzemy pomysły, nie kod; bez nowych zależności.

| # | Pomysł | Krok |
|---|---|---|
| 1 | „Anuluj” zatrzymuje pracującego agenta, a program potwierdza koniec procesu | F8 i REV-05 (kontrakt), PKG-E2E (działanie) |
| 2 | sprawdzenie logowania i limitu dostawcy, zanim zadanie zużyje próbę | F8 i REV-05 |
| 3 | obsługa odpowiedzi prawdziwych agentów: odmowa narzędzia, zdarzenia limitu, rozmiar danych | PKG-E2E |
| 4 | lista zmienionych plików z liczbą dodanych i usuniętych linii | PKG-U U4 lub U6 |
| 5 | pasek kroków: implementacja, QA, recenzja, decyzja operatora | PKG-U U4 |

Nowe ustawienia CLI potrzebne w punkcie 3 wymagają osobnej kwalifikacji przed PKG-E2E (D-MVP-92).

**PKG-F-CLOCK-01:** porównanie ujawniło też błąd w PKG-F, jeszcze przed scaleniem. Raport agenta dostawał czas rozpoczęcia pracy zamiast zakończenia, więc limit czasu zadania nie działał zgodnie ze specyfikacją. Poprawka i testy są napisane, czekają na uruchomienie i recenzję; wejdą do PKG-F przed FULL.

### Otwarte pozycje operatora

* Zgoda na PR i scalenie PKG-F, gdy będzie gotowe.
* Decyzja o przypadku 19 000 małych plików, po wynikach porównania.
* F-5 (E4): jawne idempotentne porzucenie po trwałym Q-5 Abandoned ([D-NQ-191](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)).
* Publikacja raportów koordynacji: według uznania operatora.
