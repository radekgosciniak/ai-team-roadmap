# PKG-W / PKG-A · decyzje D-MVP-29–57 · 19 grudnia 2026

**Zatwierdzone przez operatora 19 grudnia 2026** (DECYZJA-12 koordynatora rund 1–2). Podstawa:

* projekty `PKG-W-DESIGN-01` i `PKG-A-DESIGN-01` po dwóch deltach (FIX-01, FIX-02): `PKG-W-DESIGN-01-FIX-02.md` `82281f20350f6923f388fde9e555befd1ea22576609524c77b5d22b41a6e0649`, `PKG-A-DESIGN-01-FIX-02.md` `5b92fb35bb03630617bf3d2cdaa6182fff711534f149a8cdcc56ab22b6e33811`;
* recenzja delta subagenta Claude (nie Codexa): oba PASS WITH NOTES, 0 P1 / 0 P2 / 10 P3, `0392ea19904f956e96101b9179ffba9b47d9b56f5d6d6e69124f5e2dd95f6664`.

24 decyzje zatwierdzone zgodnie z rekomendacją. DW-09, DW-12 (a), DW-18, DA-01 i DA-06 zatwierdzone z warunkami recenzenta (kolumna „Stanowisko”). Pozostałe uwagi P3 (FR-W-P3-04, FR-W-P3-06, FR-A-P3-04) są kryteriami testów implementacji.

**Nie autoryzują** implementacji z realnym zapisem (D-MVP-34 blokuje do kwalifikacji natywnej) ani działań natywnych. Odblokowują syntetyczny plan implementacji PKG-W/PKG-A.

| ID | D-MVP | Temat | Rekomendacja FIX-02 | Stanowisko |
|---|---|---|---|---|
| DW-01 | 29 | rodzaj worktree | A′ + G-01…G-06 | zgoda |
| DW-02 | 30 | protokół v3 | `round`, `expectedHead`, `gitdirDigest` | zgoda |
| DW-03 | 31 | lokalizacja katalogów | dwa katalogi w `<app_data>` | zgoda |
| DW-04 | 32 | agent bez Git | „nie przyznano” | zgoda |
| DW-05 | 33 | scope jako wskazówka | bez zmian | zgoda |
| DW-06 | 34 | `IsolatedWorktree` i kwalifikacja natywna | predykat FIX-01 §3.1 | zgoda |
| DW-07 | 35 | `network=false` | „nie przyznano” | zgoda |
| DW-08 | 36 | treść okna zgody | minimum FIX-01 §7 | zgoda |
| DW-09 | 37 | blokady i limity czasu | guard tylko `fetch`, blokada magazynu | zgoda z warunkiem: całkowity porządek blokad (FR-A-P3-03) |
| DW-10 | 38 | limity rozmiaru | 20 000 / 1 GiB / 100 MiB / 2 GiB | zgoda |
| DW-11 | 39 | próg `stale` | 7 dni, nakładka | zgoda |
| DW-12 | 40 | usuwanie `quarantined`/`dirty` | (a) Z-2′ | zgoda z warunkiem: 𝕋 (lub `Cancel`) i archiwum po `.trash` (FR-W-P3-01/02) |
| DW-13 | 49 | ścieżka D w MVP | `pristine` + `secured` przy 𝕋 | zgoda |
| DW-14 | 50 | `conflict`/`merged` | poza MVP | zgoda |
| DW-15 | 51 | rundy korekty | ten sam workspace, `Implementing(r+1)` | zgoda |
| DW-16 | 52 | pliki ignorowane | (a) pełny przegląd | zgoda |
| DW-17 | 53 | LFS / symlink / submoduł | odmowa przy create | zgoda |
| DW-18 | 54 | minimalna wersja Git | `--attr-source`, `--no-auto-maintenance` | zgoda z warunkiem: G-05 obejmuje `usr\bin` / instalacja niezapisywalna (FR-W-P3-03) |
| DA-01 | 41 | źródło raportu | (a) NQ-2; (b) w ramach A | zgoda z warunkiem: kolizja `reportPath`, kolejność przy awarii (FR-A-P3-01/02) |
| DA-02 | 42 | magazyn i pojemność | 256 / 2 GiB, rezerwacje | zgoda |
| DA-03 | 43 | wiązanie w brokerze | `EvidenceRef`, klucz deterministyczny | zgoda |
| DA-04 | 44 | autor, brak podpisu | `--no-gpg-sign` | zgoda |
| DA-05 | 45 | limity diffu | 500 / 4 MiB / 1000 | zgoda |
| DA-06 | 46 | retencja | 30 dni od 𝕋 | zgoda z warunkiem: ścieżka operatora przy trwałym ? (FR-W-P3-05) |
| DA-07 | 47 | bundle w rekordzie | obowiązkowy, 3a świeże | zgoda |
| DA-08 | 48 | IPC tylko do odczytu | bajty z bufora | zgoda |
| DA-09 | 55 | kwalifikacja eksportu recenzji | (a) `ReviewExport`, gitdir 3a | zgoda |
| DA-10 | 56 | inna wersja Git | 3a + ścisłe 3b, 3c ta sama wersja | zgoda |
| DA-11 | 57 | raport za duży | `report.state = refused` | zgoda |

## Runda 3 · decyzje wdrożeniowe (D-MVP-58–79)

Plan implementacji PKG-W-A-IMPL-PLAN-01-FIX-01. Recenzje subagentów Claude są wstępne według DECYZJA-01. Żadna decyzja nie autoryzuje realnego zapisu (D-MVP-34) ani działań natywnych.

| D-MVP | Rozstrzygnięcie |
|---|---|
| 58 | Plan implementacji i PKGI-Q-01..13 według rekomendacji. D-1 (runner przyjmuje tylko `&GitOp`) przed S2, D-2..D-7 jako kryteria testów. |
| 59 | S0+S1: B w stanie `secured` tylko jako `git bundle`. Dla `quarantined` obowiązuje wyjątek FR-W-P3-01. |
| 60 | PKG-U/PKG-F: testy, które dziś przypinają brak podłączenia PKG-W i v3 do IPC i `Store`, zostają bez zmian. Plan PKG-U zawiera jawny krok „wycofanie testów wykluczenia” jako wyjątek zatwierdzany przez operatora, z listą testów i testami zastępczymi. Bez tej zgody PKG-U nie podłącza PKG-W. |
| 61 | S2: `FETCH_BUNDLE_LIMIT = 5` (PKGI-Q-01: najmniejszy limit bez porażki w ≥30 powtórzeniach, ≤8). Git na hoście 2.49.0 → ≥2.49.1/2.50.1, do wykonania przez operatora, potem powtórzenie INTEGRATION S2. Bez `transfer.bundleURI`. |
| 62 | S3: errata planu — termin `project_folders::` (0 testów) zastąpiony `execution_workspace::it_normalize_tests`. Limity gitdir 100 000 wpisów, 2 GiB łącznie, 2 GiB na plik, ścieżka 259 jako startowe (addendum DW-10). Create odmawia, gdy ścieżka gitdir + 80 > 259. R-01 bez deklaracji weryfikacji natywnej do testu z uprawnieniem do symlinków. Skan drzewa przed każdym wywołaniem Git (G-01 krok 1) wiążący od S4. |
| 63 | S4: R-17 po fetch do gitdir backendu (errata projektu). Limity rozmiaru drzewa sprawdzane przed checkout przez `ls-tree -r -l -z` w S5. `sourceRootDigest` tymczasowo z digestu ścieżki, do powiązania z `rootDigest` w wycinku admit/bind. `.trash` obowiązkowe w ścieżce D. |
| 64 | S5 (P2-1 wydajność audytu A): wszystkie bloby audytu jednym wywołaniem Git z tych samych buforów, bez filtrów; skan G-01 przed każdym wywołaniem. Kody `auditRetry`, `workspaceAudited`, `reportInvalid` przyjęte. Realizacja: `git apply --cached --binary` (istniejący wiersz G-03), ≤4 wywołania, 1200 plików 24,6 s. |
| 65 | S5-FIX-03 (P2-N1): łatka audytu A dzielona na porcje ≤256 MiB danych, G-01 przed każdą porcją; kontrakt DW-10 1 GiB zachowany bez nowego kodu błędu (limit Git 1023 MiB na łatkę). Testy na mutanty M5 i M6b. 21.12.2026, wariant (a), rejestr DECYZJA-33; Q-FX03-1 (koordynator): wiąże ścisłe ≤256 MiB na porcję, „≤8 wywołań dla 1 GiB” było szacunkiem. |
| 66 | 21.12.2026 · S6 Q-S6-1..3, wariant (a)/(a)/(a): `core.commitGraph=false` w G-02 + zakaz `objects/info/commit-graph(s)` w G-01; `GIT_AUTHOR_DATE`/`GIT_COMMITTER_DATE` tylko dla `CommitTree`, wyłącznie z `createdAt` (lista 14 → 16); indeks tymczasowy w `<app_data>\execution-git-tmp\<workspaceId>.p3.index`, lista dozwolonych wpisów gitdir `HEAD`, `config`, `objects`, `refs`, `packed-refs`. Wyjątkowa, jawna zmiana dwóch przypiętych testów S2 (tylko rozszerzenie oczekiwań). Uzasadnienie: izolacja wszystkich operacji i deterministyczne K zgodnie z C-02. Rejestr DECYZJA-36. |
| 67 | 21.12.2026 · P3-10, wariant (a): G-02 GLOBAL_FLAGS + `-c core.multiPackIndex=false -c pack.useBitmaps=false` (43 → 47 pozycji, na końcu); jedyna edycja istniejącego testu `git_ops_tests::g02_global_flags_exact`, RED przed GREEN, realizacja w S7a. Uzasadnienie: podrzucone MIDX/bitmapy w `objects/pack` mogłyby wpływać na odczyt i bundle; flaga usuwa TOCTOU skanu. Rejestr DECYZJA-39. |
| 68 | 22.12.2026 · P3-S7A-4, `*.rev` w G-01, wariant (a): G-02 GLOBAL_FLAGS + `-c pack.writeReverseIndex=false -c pack.readReverseIndex=false` (47 → 51 pozycji, na końcu), następnie odmowa `objects/pack/*.rev` w G-01. Jedyne dozwolone edycje istniejących testów: rozszerzenie oczekiwań w `g02_global_flags_exact` i `d39_g02_ends_with_midx_and_bitmaps_off`; RED przed GREEN, nowe testy dla obu flag i odmowy; realizacja w S7AB-FIX-02. Uzasadnienie: Git 2.49 domyślnie zapisuje `pack-<sha>.rev` i czyta go przy bundle/pack-objects; sama odmowa w G-01 skwarantannowałaby własny gitdir. Rejestr DECYZJA-43. |
| 69 | 22.12.2026 · PKG-F, źródło tożsamości ról, wariant (b) (operator): F0–F6 na katalogu syntetycznym (odwzorowanie `fixture::REGISTRY`); F7 = REV-04 (`Broker::with_registry`, recenzja Codex B) przed PKG-E2E. Blokuje F7 i PKG-E2E. Rejestr DECYZJA-46. |
| 70 | 22.12.2026 · PKG-F, nieważny werdykt lub wynik QA, wariant (a) (operator): bez raportu, dowód w kwarantannie, wygaśnięcie claimu → `ReplaceOffer`, druga porażka → `Blocked{AttemptLimit}`. Bez fabrykowania treści i bez zmiany kontraktu; wariant (c) do ponownej oceny w F7 razem z D-MVP-78. Blokuje F4. Rejestr DECYZJA-46. |
| 71 | 22.12.2026 · PKG-F, QA w MVP, wariant (a) (koordynator): syntetyczny wykonawca QA, w raportach oznaczony jako niedowodowy; realne QA jest warunkiem PKG-E2E. Rejestr DECYZJA-46. |
| 72 | 22.12.2026 · PKG-F, ten sam dostawca dla implementera i recenzenta, wariant (a) (operator): PKG-F nigdy nie buduje waivera. Blokuje F2. Rejestr DECYZJA-46. |
| 73 | 22.12.2026 · PKG-F, restart a budżet prób, wariant (a) (operator): bez zmian, fail-closed. Dwa zamknięcia aplikacji w trakcie jednego kroku dają `Blocked{AttemptLimit}`; ponowna próba wymaga nowej rewizji zadania. Blokuje F5. Rejestr DECYZJA-46. |
| 74 | 22.12.2026 · PKG-F, magazyn, wariant (a) (koordynator): `<app_data>\execution-workflow\broker-<n>\`, otwieranie i sesja leniwe, jeden aktywny magazyn, rotacja przy `capacityExceeded`/`CancelOnly` po zakończeniu przebiegów, magazyny archiwalne tylko do odczytu. Rejestr DECYZJA-46. |
| 75 | 22.12.2026 · PKG-F, księga F-002, wariant (a) (koordynator): PKG-F jej nie zapisuje; wycofanie w PKG-U według D-MVP-60. Rejestr DECYZJA-46. |
| 76 | 22.12.2026 · PKG-F, brief, wariant (a) (koordynator): `CC-AGENT-BRIEF/1` po stronie PKG-F, z kanałami `trusted` i `untrusted` oraz limitami; bez zmian w brokerze. Rejestr DECYZJA-46. |
| 77 | 22.12.2026 · PKG-F, droga kodu PKG-W/A, wariant (a) (operator): adapter i łańcuch F8 tylko w `#[cfg(test)]` (wzorzec `a_facade`); istniejące testy wykluczenia (`rf_s0_p2_1`, `rf_s1_p3_3_*`, `ipc_exclusion_tests`) bez zmian. Wycofanie tych testów procedurą D-MVP-60 to osobna decyzja w PKG-U. Blokuje F3b, F5 i F8. Rejestr DECYZJA-46. |
| 78 | 22.12.2026 · PKG-F, lease realnego agenta: **odroczona** do czasu przed PKG-E2E, nie blokuje PKG-F. Opcje: (a) dłuższy stały `LEASE_MS` (nowy kontrakt), (b) polecenie odnowienia claimu w REV-04, (c) zwolnienie claimu (`Release`). Rekomendacja zmieniona z (b)+(c) na **(a)+(c)**: każde odnowienie claimu to zdarzenie w dzienniku i łamie granicę 68 / 72 z CAP-04; (b) tylko z limitem odnowień i nowym dowodem CAP-04. Rejestr DECYZJA-46. |
| 79 | 22.12.2026 · P3-S7B-2, strukturalnie błędny `.lock` magazynu (katalog albo symlink), wariant (a): sprawdzenie `plain_kind(.lock)` przed `acquire` w admission i publikacji, wynik `candidateTampered`; `store_lock::acquire` bez zmian. Jedyna edycja istniejącego testu: w `it_p3_s7b_1_symlink_as_store_lock_never_a_lock` asercja `STORE_BUSY` → `STORE_TAMPERED` (kryterium zaostrzone; test NATIVE PENDING na tym hoście). RED przed GREEN, nowe testy dla katalogu i symlinku na obu ścieżkach; realizacja w S7c-2 (`208570d`), w recenzji S7c-2 ACCEPTED. Uzasadnienie: dotąd ponawianie zapętlało się do interwencji operatora, a podmiana nie była rozpoznawana jako manipulacja. Rejestr DECYZJA-44. |

Stan wycinków: S0, S1, S2 (+FIX-01), S3 (+FIX-01), S4 (+FIX-01) — PASS WITH NOTES w recenzjach wstępnych, 0 P1/P2. Ostatnia baza `feat/pkgw-s4` @ `4cf410c`: FAST 157/0, INTEGRATION 95/0/1. S5 + FIX-01/02 (`a67ced1`): recenzja wstępna PASS WITH CONDITIONS (0/1/8), FAST 188/0, INTEGRATION 107/0/1; S5-FIX-03 (0/0/6) i S5-FIX-04 przyjęte wstępnie (FAST 200/0); S6 + S6-FIX-01 (`9680efa`) S6 ACCEPTED (wstępnie), FAST 238/0, INTEGRATION 15/0; S7a (FAST 247/247) i S7b (`4bfd699`, FAST 288/288) ACCEPTED WITH CONDITIONS (wstępnie, po 0/1/6); S7AB-FIX-01 (`8668e80`) i S7AB-FIX-02 (D-MVP-68, `24d08bc`, FAST 297/297) zamykają oba P2 — S7a i S7b ACCEPTED (wstępnie). S7c-1 + S7C-1-FIX-01 oraz S7c-2 + S7C-2-FIX-01 (z D-MVP-79) ACCEPTED (wstępnie); FAST 315/315, INTEGRATION 60/60 i 50/50, 2 testy symlink NATIVE PENDING. S7d w toku, specyfikacja S8 w toku, S9 do wykonania. PKG-F (D-MVP-69–78): projekt i F0 przyjęte z warunkami, F0-FIX-01 + F1 w recenzji, F2 w toku.
