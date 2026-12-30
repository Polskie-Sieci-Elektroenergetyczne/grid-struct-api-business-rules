# Changelog

W tym pliku znajdują się informacje o nowych, zmienionych lub poprawionych regułach walidacji dla API danych strukturalnych. 


> Format logu zmian zgodnie z [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

Uwaga: część kodów reguł została użyta ponownie dla innych reguł (np. `MWE_PM_02_01`). Kody w istniejących
implementacjach i testach należy zmienić zgodnie z tabelami w sekcji „Numeracja reguł”.

### Dodano
- nazwy sekcji w kolumnie „Nazwa atrybutu PWDS”, m.in. „Istotne terminy”, „Istotne daty”, „Dane podstawowe”, „Parametry mocowe MWE - magazyny”, „Parametry modułów PV”, „Typ ESP”
- funkcję transformatora „Generacja OZE” w warunku wymagalności ZWE w regule `TR_DI_01_05` (ZDRT, ZADST)

### Zmieniono
- numerację reguł w ZDRMWE, ZADSMWE, ZADSMEE, ZDRPzW, ZDRT, ZDRLE i ZDRLWM w celu zapewnienia unikalności kodów (szczegóły w sekcji „Numeracja reguł”)
- kod komunikatu Zgłoszenie danych rejestracyjnych Rozdzielni z ZRDR na ZDRR
- reguły `R_CD_00_01` (ZDRR), `PzW_CD_00_01` (ZDRPzW) i `TR_CD_00_01` (ZDRT) - zamiast wszystkich sekcji wskazano sekcje wymagane:
  - ZDRR: Istotne daty, Dane podstawowe
  - ZDRPzW: Istotne terminy, Dane podstawowe
  - ZDRT: Istotne terminy, Dane podstawowe, Parametry elektryczne uzwojeń, Obciążalność, Parametry regulacji elektrycznej
- reguły `MWE_PM_01_01`, `MWE_PM_01_02` i `MWE_PM_01_03` (ZDRMWE, ZADSMWE) - usunięto kategorię „inne”
- regułę `MWE_PM_01_02` (ZDRMWE, ZADSMWE) - MWE MIX może zawierać maksymalnie dwie kategorie (wcześniej trzy)
- regułę `TR_DI_01_03` (ZDRT, ZADST) - usunięto parametr „nazwa pola”; reguła dotyczy znacznika „z innej stacji” (`otherSubstation1` ... `otherSubstation4`)
- reguły `MWE_OB_01_03`, `MWE_OB_01_04` (ZADSMWE) i `MEE_OB_01_03`, `MEE_OB_01_04` (ZADSMEE) - rozróżniono rezerwę RRᴳ i RRᴰ
- regułę `MEE_RNMB_01_04` (ZADSMEE) - charakterystyka U=f(Q/P) z parametrami Qind/Pmax i Qpoj/Pmax dla trybu ładowania i rozładowania, atrybut `ufqpCharacteristics`
- komunikaty błędów reguł `MWE_PM_01_03` i `MWE_PM_03_01`, `MWE_PM_03_02` (ZDRMWE) na „Brak wymaganych parametrów”

### Naprawiono
- treść reguł `TR_DU_01_01`, `TR_DU_01_02` i `TR_DU_01_03` (ZDRT, ZADST) - warunek odrzucenia dotyczy unikalności oznaczeń i par uzwojeń, a nie nazwy ZWE
- kierunek mocy dla MWE z członem pompowym (ZDRMWE, ZADSMWE): `MWE_PM_04_02` - pompowanie, `MWE_PG_01_01` - pobór
- nazwę komunikatu w regule `MWE_CD_01_01` (ZADSMWE) - aktualizacja danych strukturalnych zamiast danych rejestracyjnych
- treść reguł dat w ZDRT, ZDRLE i ZDRLWM - wskazano właściwy obiekt i datę, z którą porównywana jest data wprowadzenia do eksploatacji
- oznaczenie praca w trybie PPW (wcześniej PP) w regule `MWE_CD_01_12` (ZADSMWE)
- nazwę atrybutu `operationEndDate` (wcześniej `operationEndtDate`) w regułach dat w ZDRSZ, ZDRPzW, ZDRT, ZDRLE, ZDRLWM, ZDRBK, ZDRDK, ZDRSP i ZDRF
- nazwę atrybutu kodu stacji w regule `SE_DI_01_01` (ZDRSE) - `code` zamiast `shortName`
- nazwy atrybutów MWE:
  - `MWE_CD_01_01`, `MWE_PM_01_03` (ZADSMWE) - nazwy grup `generatorChange...` zamiast `generatorRegistration...`
  - `MWE_IMP_01_01` (ZDRMWE, ZADSMWE) - `mrid` zamiast `mRID`
  - `MWE_PM_01_03` (ZDRMWE, ZADSMWE) - parametr „Moc maksymalna ładowania” dla `chargePMax`
  - `MWE_FCR_01_02` (ZADSMWE) - `fcrDownDeadbandScopeTo` zamiast `fcrUpDeadbandScopeTo`
  - `MWE_PM_01_03` (ZDRMWE, ZADSMWE) - usunięto `sourceCategoryCd`
  - `MWE_RNMB_01_03` (ZADSMWE) - zakres mocy biernej pojemnościowej: `rangeOfPowerPassiveCapacity`, `rangeToPowerPassiveCapacity`
  - `MWE_RNMB_01_05` (ZADSMWE) - `generatorChangePfuCharacteristics[].p1` ... `p20` zamiast `percentOfGeneratedPower`
  - `MWE_MPV_01_01` (ZADSMWE) - `tem` zamiast `trackingSystems`
- nazwy atrybutów MEE:
  - `MEE_DI_01_01`, `MEE_DI_01_02` (ZDRMEE, ZADSMEE) - `identification` zamiast `identityParams`
  - `MEE_DI_01_02` (ZDRMEE, ZADSMEE) - `businessPartner` zamiast `owner`
  - `MEE_FCR_01_02` (ZADSMEE) - `fcrDownDeadbandScopeTo` zamiast `fcrUpDeadbandScopeTo`
  - `MEE_PM_02_02` (ZDRMEE, ZADSMEE) - `generatorAggregate` zamiast `storageAggregate`
  - `MEE_RNMB_01_02` (ZADSMEE) - `pfuCharacteristics[].p1` ... `p20` zamiast `qfuCharacteristics` i `percentOfGeneratedPower`
  - `MEE_aFRR_01_01`, `MEE_aFRR_01_02` (ZADSMEE) - `afrrConsumption`, `afrrGeneration` oraz `afrrReserve...` zamiast `affr...` i `secReserve...`
  - `MEE_OIO_01_01` (ZADSMEE) - nazwy atrybutów rozruchu autonomicznego zgodne ze specyfikacją API

### Dokumentacja
- rozdzielono sklejone nazwy atrybutów w kolumnach „kod atrybutu” i „Nazwa atrybutu PWDS”
- dodano brakujące spacje pomiędzy nazwami parametrów w komunikatach
- poprawiono błędy literowe i ujednolicono sformułowania
- poprawiono kod komunikatu ZDRR w spisie treści w `README.md`

### Numeracja reguł

#### ZDRMWE i ZADSMWE - parametry mocowe

| Poprzedni kod | Nowy kod | Reguła |
|---|---|---|
| `MWE_PM_02_01` | `MWE_PM_01_01` | sekcja dla jednej kategorii |
| `MWE_PM_02_02` | `MWE_PM_01_02` | MWE MIX – maksymalnie dwie kategorie |
| `MWE_PM_02_03` | `MWE_PM_01_03` | MWE hybrydowe – sekcja magazynu |
| `MWE_PM_01_04` | `MWE_PM_02_01` | MWE MIX – kod PPE dla kategorii |
| `MWE_PM_02_01` | `MWE_PM_03_01` | MWE typu D – kod generatora |
| `MWE_PM_02_02` | `MWE_PM_03_02` | MWE typu A, B, C – agregat |
| `MWE_PM_02_03` | `MWE_PM_03_03` | modelowanie indywidualne – kod generatora (tylko ZADSMWE) |
| `MWE_PM_03_01` | `MWE_PM_04_01` | człon pompowy – moce kategorii |
| `MWE_PM_03_02` | `MWE_PM_04_02` | człon pompowy – parametry mocowe MWE |

#### ZADSMWE - struktura komunikatu

Kod `MWE_CD_01_03` (cieplne lub biogaz) pozostaje bez zmian.

| Poprzedni kod | Nowy kod | Reguła |
|---|---|---|
| `MWE_CD_01_03` | `MWE_CD_01_04` | woda, ZWE jest ESP – czasy zmiany stanów |
| `MWE_CD_01_04` | `MWE_CD_01_05` | ZWE jest ESP – zabezpieczenia U i f |
| `MWE_CD_01_05` | `MWE_CD_01_06` | SY MWE, ESP – zabezpieczenia U generatora |
| `MWE_CD_01_06` | `MWE_CD_01_07` | SY MWE, ESP – zabezpieczenia f turbozespołu |
| `MWE_CD_01_07` | `MWE_CD_01_08` | fotowoltaika – moduły PV, inwertery, redysponowanie |
| `MWE_CD_01_08` | `MWE_CD_01_09` | fotowoltaika – dodatkowo zabezpieczenia inwertera |
| `MWE_CD_01_08` | `MWE_CD_01_10` | wiatr |
| `MWE_CD_01_09` | `MWE_CD_01_11` | PPM |
| `MWE_CD_01_10` | `MWE_CD_01_12` | SY MWE |
| `MWE_CD_01_11` | `MWE_CD_01_13` | cieplne lub woda – ograniczenia ruchowe |

#### ZADSMEE

| Poprzedni kod | Nowy kod | Reguła |
|---|---|---|
| `MWE_CD_01_01` | `MEE_CD_01_01` | dane telemetryczne MEE bez modelowania indywidualnego |

#### ZDRPzW, ZDRT, ZDRLE i ZDRLWM - istotne terminy

Końcówki dotyczą kodów z przedrostkami `PzW_`, `TR_`, `LE_` i `LWM_`. Pary `02_03` i `03_03` nie występują w ZDRLE.

| Poprzednia końcówka | Nowa końcówka | Data wprowadzenia do eksploatacji porównywana z |
|---|---|---|
| `IT_01_01` | `IT_01` | data zakończenia eksploatacji |
| `IT_01` | `IT_02` | data rozpoczęcia eksploatacji obiektu |
| `IT_02` | `IT_03` | data zakończenia eksploatacji obiektu |
| `IT_01_01` | `IT_02_01` | data rozpoczęcia eksploatacji rozdzielni |
| `IT_02_01` | `IT_03_01` | data zakończenia eksploatacji rozdzielni |
| `IT_01_02` | `IT_02_02` | data rozpoczęcia – drugi obiekt powiązany |
| `IT_02_02` | `IT_03_02` | data zakończenia – drugi obiekt powiązany |
| `IT_01_03` | `IT_02_03` | data rozpoczęcia – trzeci obiekt powiązany |
| `IT_02_03` | `IT_03_03` | data zakończenia – trzeci obiekt powiązany |

Drugi obiekt powiązany: szyna (ZDRPzW), pole (ZDRT, ZDRLE, ZDRLWM). Trzeci obiekt powiązany: pole mostkowe (ZDRPzW), ZWE (ZDRT), transformator (ZDRLWM).

## [1.0.0-alpha] - 2026-10-08

Wersja inicjalna

[Unreleased]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api-business-rules/compare/v1.0.0-alpha...HEAD
[1.0.0-alpha]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api-business-rules/releases/tag/v1.0.0-alpha
