# Stan · 1.01.2027 · runda 3

Koordynator rundy 3 (sesja Claude). Stan na 1.01.2027; obejmuje prace od 22.12.2026 (20:24) do 23.12.2026 oraz z 1.01.2027. Bez działań natywnych, TPM, P10 i logowań. 36 znanych awarii `provider_accounts::recovery` raportowane osobno (nie ukryte, nie nowe). AUTH-NQ-A–H pozostają zamknięte. Recenzje subagentów Claude są wstępne według DECYZJA-01. Poprzedni stan: [CURRENT-STATUS-2026-12-22-LATE](CURRENT-STATUS-2026-12-22-LATE.md).

**Znaczenie statusów:** „na main” oznacza scalony PR. „Przyjęte” oznacza pozytywną recenzję na gałęzi, która **nie jest jeszcze scalona**. Functional MVP **NIE JEST PRZYJĘTY**.

**Roadmapa:** [PR #10](https://github.com/radekgosciniak/ai-team-roadmap/pull/10) (merge `66379e3`) opublikował stan z późnego wieczora 22.12 (DECYZJA-49/50/51, D-MVP-80..93).

## Na main od ostatniej aktualizacji

`main` = `5b3529c`.

| PR | Zakres | Merge |
|---|---|---|
| [#110](https://github.com/radekgosciniak/AI-Development-Team/pull/110) | Frontend: regresje B, prawdziwe komunikaty, #22 (a), D-F001-1 (DECYZJA-51) | `021b794` |
| [#111](https://github.com/radekgosciniak/AI-Development-Team/pull/111) | Frontend: aktualizacja testów i usunięcie `SIMPLIFIED_RUN` (DECYZJA-51, DECYZJA-53) | `7616329` |
| [#112](https://github.com/radekgosciniak/AI-Development-Team/pull/112) | PKG-U U1, U1a i U2: sekcja „Przebieg zadania”, tylko frontend | `5b3529c` |

Linia bazowa 25 niepowodzeń frontendu z 22.12 jest zamknięta: na gałęzi PR #111 zestaw dał 1056 zaliczonych, 0 niepowodzeń, 11 pominiętych. Przy scalaniu PR #112 inna metoda uruchomienia pokazała 1 niepowodzenie (`preview-bridge`), obecne także na main; ustalenie jednej metody jest w backlogu.

## Przyjęte, niescalone

| Pakiet | Recenzja (P1/P2/P3) | Testy | Na co czeka |
|---|---|---|---|
| PKG-W/A S0–S8 | **ACCEPTED**; S8 delta 0/0/2 | FULL 23.12 na gałęzi integracyjnej: 0 nowych regresji; 1.01 po dołączeniu main: FAST 640/641 | zmiana wersji Git na maszynie testowej, FULL, PR |
| PKG-W/A S9 | **ACCEPTED WITH CONDITIONS**; Claude 0/0/10, Codex B 0/0/1 | 778/778 | scalenie po S0–S8 |
| PKG-F F0–F6 | **ACCEPTED**; F4 przez Codex B, F6 delta 0/0/3 | FAST 178/178 | DECYZJA-60 (B), FULL, PR |
| PKG-F F7 (REV-04) | **ACCEPTED** przez Codex B, delta 0/0 | FAST 179/179 | razem z PKG-F |
| PKG-F F-HOST-U | **ACCEPTED** 0/0/6 | FAST 198/198 | razem z PKG-F |
| PKG-F F-SUP | **ACCEPTED** 1.01.2027, 0/0/9 | FAST 208/208 | razem z PKG-F |
| PKG-U U3, część niezależna | **ACCEPTED** | FAST 35/35 | FULL, PR |

Uwagi P3 w backlogu (DECYZJA-58). Część z nich trzeba rozstrzygnąć przed okablowaniem U4 i U6.

**FULL z 23.12 (PKG-W/A S0–S8):** 68 niepowodzeń, wszystkie sklasyfikowane: 36 znanych `recovery`, 31 BLOCKED z powodu braku testowego PKI, 1 test niestabilny pod obciążeniem (w izolacji 3/3 PASS). Dla aktualnego kandydata FULL jeszcze nie uruchomiono.

**FAST 640/641 z 1.01:** jedyny test, który nie przechodzi, dotyczy dużych danych i przekracza limit czasu 120 s. Pomiar wskazał spowolnienie `git apply` dla dużych plików w Git 2.55 i nowszych. FULL wstrzymany do zmiany wersji Git.

## W toku

* **DECYZJA-60 (B):** zmiana dwóch testów statycznych PKG-W/A, tak aby pomijały pliki testowe PKG-F zadeklarowane jako `#[cfg(test)]`. Osobna gałąź, potem niezależna recenzja. Warunek scalenia PKG-F.
* **PKG-W-GIT-01** (DECYZJA-61 i DECYZJA-62 (a)): specyfikacja. Implementacja nie rozpoczęta. Pakiet jest oddzielony od scalenia PKG-W/A.

## Decyzje od PR #10

Wszystkie poniższe zatwierdził operator. Opis: [PKG-W/A · decyzje bez numeru D-MVP](PKG-W-A-MVP-DECISIONS-2026-12-19.md).

| Rejestr | Temat |
|---|---|
| DECYZJA-52 (c) | wiązanie brokera jedynym źródłem danych przebiegu w kandydacie; pin w F3b |
| DECYZJA-53 | zgoda na zmianę 4 dodatkowych testów frontendu; usuwanie katalogu profilu jako osobne zadanie |
| DECYZJA-54, 57 | dwie zmiany testu statycznego S8 potrzebne dla S9; wykonane i przyjęte |
| DECYZJA-55 | F6: zmiana dwóch istniejących testów statycznych; wykonana i przyjęta |
| DECYZJA-56 | D-MVP-78 i D-MVP-70 (c) poza F7, jako REV-05 przed PKG-E2E |
| DECYZJA-58 | scalanie przyjętych etapów na bieżąco, P3 do backlogu, PKG-U równolegle |
| DECYZJA-59 (a) | dostęp PKG-U do fasady PKG-F; do wykonania przy okablowaniu U3/U4 |
| DECYZJA-60 (B) | testy statyczne PKG-W/A a pliki testowe PKG-F; w toku |
| DECYZJA-61, 62 (a) | pakiet PKG-W-GIT-01: drugi układ instalacji Git for Windows i duże pliki przy Git 2.55+ |

Stałe zasady z 1.01.2027: każde scalenie do main wymaga zgody operatora. Zastępuje to w tym zakresie DECYZJA-58.

## Kolejność scaleń

1. **PKG-W/A S0–S8:** zmiana wersji Git, FAST, FULL, PR.
2. **PKG-W/A S9:** FULL, PR.
3. **DECYZJA-60 (B):** po recenzji.
4. **PKG-F F0–F7, F-HOST-U i F-SUP:** odświeżenie gałęzi integracyjnej, FULL, PR.
5. **PKG-U U3, część niezależna:** FULL, PR.

## Droga do Functional MVP

Ścieżka krytyczna **bez zmian**: PKG-Q → PKG-W/A → PKG-F → PKG-U → PKG-E2E → akceptacja.

| # | Krok (13.12) | Stan 1.01.2027 |
|---|---|---|
| 1 | PKG-Q | **Gotowe** w zakresie syntetycznym ([PR #105](https://github.com/radekgosciniak/AI-Development-Team/pull/105)). Prawdziwy Stage C wymaga osobnej autoryzacji. |
| 2–3 | PKG-W i PKG-A | **S0–S9 przyjęte, niescalone.** Zostały scalenia i PKG-W-GIT-01. [D-MVP-34](PKG-W-A-MVP-DECISIONS-2026-12-19.md) obowiązuje: brak realnej ścieżki zapisu. |
| 4 | PKG-F | **F0–F7, F-HOST-U i F-SUP przyjęte, niescalone.** Zostały F3b (po scaleniu S8), potem F8, oraz REV-05 (D-MVP-78, D-MVP-70 (c)). |
| 5 | PKG-U | **U1, U1a i U2 na main; część niezależna U3 przyjęta, niescalona.** Zostały okablowanie U3 (po scaleniu PKG-F), U4, U5 i U6. |
| 6 | PKG-E2E | TODO. Warunki wstępne bez zmian: realne QA (D-MVP-71), REV-05, zakwalifikowany dostawca dla 3 ról (D-MVP-92), `CC-PROJECT-DEFAULTS/2` (D-MVP-89); F7 (REV-04) przyjęte, czeka na scalenie. |
| 7 | Akceptacja MVP | TODO. |
| 8 | Pilot Verstano | TODO; dopiero po akceptacji MVP. |

**Ścieżki B3.1 / Trust Broker.** Bez zmian: NQ-RETRY-01 (PR #108) i E4 (PR #109) na main; PS-2 i S-6 zaparkowane, wznowienie tylko osobną decyzją.

### Otwarte pozycje operatora

* Zmiana wersji Git na maszynie testowej (zgoda jest, wykonuje operator po zakończeniu prac nad DECYZJA-60). Zastępuje wcześniejszą pozycję o aktualizacji Git.
* Zgoda na każde scalenie do main.
* Ewentualne zmiany istniejących testów w PKG-W-GIT-01: osobna zgoda.
* F-5 (E4): jawne idempotentne porzucenie po trwałym Q-5 Abandoned ([D-NQ-191](PKG-Q-NATIVE-DECISIONS-2026-12-14.md)).
* Publikacja raportów koordynacji: według uznania operatora.

Usunięte z listy: D-P2-01–15 (TEST-INFRA PKG-2). Rejestr koordynatora zapisuje ich zatwierdzenie 19.12.2026; wcześniejsze stany podawały je błędnie jako otwarte.
