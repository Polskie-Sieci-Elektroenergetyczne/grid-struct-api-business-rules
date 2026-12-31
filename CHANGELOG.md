# Changelog

W tym pliku znajdują się informacje o nowych, zmienionych lub poprawionych regułach walidacji dla API danych strukturalnych. 


> Format logu zmian zgodnie z [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Dodano
- Brakujące spacje pomiędzy nazwami parametrów w komunikatach.
- Nazwy sekcji w kolumnie „Nazwa atrybutu PWDS”, m.in. „Istotne terminy”, „Istotne daty”, „Dane podstawowe”, „Parametry mocowe MWE - magazyny”, „Parametry modułów PV”, „Typ ESP”.

### Zmieniono
- Numerację reguł ZDRMWE, ZADSMWE, ZADSMEE, ZDRPzW, ZDRT, ZDRLE i ZDRLWM w celu zapewnienia unikalności identyfikatorów i wyeliminowania duplikatów.
- Treść dokumentacji poprzez poprawienie błędów literowych i ujednolicenie sformułowań.
- Kod komunikatu Zgłoszenie danych rejestracyjnych Rozdzielni z ZRDR na ZDRR.
- Reguły `TR_CD_00_01` (ZDRT), `R_CD_00_01` (ZDRR) i `PzW_CD_00_01` (ZDRPzW) poprzez uwzględnienie wymaganych segmentów komunikatów:
  - ZDRR: Istotne daty, Dane podstawowe.
  - ZDRPzW: Istotne terminy, Dane podstawowe.
  - ZDRT: Istotne terminy, Dane podstawowe, Parametry elektryczne uzwojeń, Obciążalność, Parametry regulacji elektrycznej.
- Reguły `MWE_PM_04_02` oraz `MWE_PG_01_01` (ZDRMWE i ZADSMWE) poprzez ujednolicenie nazewnictwa kierunków pompowania i poboru.
- Reguły `TR_DU_01_01`, `TR_DU_01_02`, `TR_DU_01_03` (ZDRT i ZADST) poprzez dostosowanie opisu warunku odrzucenia zgłoszenia do warunków walidacji.
- Reguły `MWE_PM_01_01` i `MWE_PM_01_02` (ZDRMWE i ZADSMWE) poprzez usunięcie kategorii „Inne” z zakresu dostępnych kategorii; MWE MIX może zawierać maksymalnie dwie kategorie (wcześniej trzy).
- Regułę `TR_DI_01_05` (ZDRT i ZADST) poprzez rozszerzenie warunku wymagalności ZWE o funkcję transformatora „Generacja OZE”.
- Regułę `TR_DI_01_03` (ZDRT, ZADST) - usunięto parametr „nazwa pola”.
- Reguły `MWE_OB_01_03`, `MWE_OB_01_04` (ZADSMWE) i `MEE_OB_01_03`, `MEE_OB_01_04` (ZADSMEE) - w kolumnie kody atrybutów rozróżniono rezerwę RRᴳ i RRᴰ.
- Regułę `MEE_RNMB_01_04` (ZADSMEE) - w kolumnie kody atrybutów dodano nazwę sekcji.

### Naprawiono
- Treść reguł dotyczących dat w ZDRT, ZDRLE i ZDRLWM - wskazano obiekt, z którym porównywana jest data wprowadzenia do eksploatacji.
- Nazwę atrybutu kodu stacji w regule `SE_DI_01_01` (ZDRSE) - `code` zamiast `shortName`.
- Nazwy atrybutów MWE:
  - `MWE_CD_01_01`, `MWE_PM_01_03` (ZADSMWE) - nazwy grup `generatorChange...` zamiast `generatorRegistration...`
  - `MWE_IMP_01_01` (ZDRMWE, ZADSMWE) - `mrid` zamiast `mRID`
  - `MWE_PM_01_03` (ZDRMWE, ZADSMWE) - parametr „Moc maksymalna ładowania” dla `chargePMax`
  - `MWE_FCR_01_02` (ZADSMWE) - `fcrDownDeadbandScopeTo` zamiast `fcrUpDeadbandScopeTo`
  - `MWE_PM_01_03` (ZDRMWE, ZADSMWE) - usunięto `sourceCategoryCd`
  - `MWE_RNMB_01_03` (ZADSMWE) - zakres mocy biernej pojemnościowej: `rangeOfPowerPassiveCapacity`, `rangeToPowerPassiveCapacity`
  - `MWE_RNMB_01_05` (ZADSMWE) - `generatorChangePfuCharacteristics[].p1` ... `p20` zamiast `percentOfGeneratedPower`
  - `MWE_MPV_01_01` (ZADSMWE) - `tem` zamiast `trackingSystems`
- Nazwy atrybutów MEE:
  - `MEE_DI_01_01`, `MEE_DI_01_02` (ZDRMEE, ZADSMEE) - `identification` zamiast `identityParams`
  - `MEE_DI_01_02` (ZDRMEE, ZADSMEE) - `businessPartner` zamiast `owner`
  - `MEE_FCR_01_02` (ZADSMEE) - `fcrDownDeadbandScopeTo` zamiast `fcrUpDeadbandScopeTo`
  - `MEE_PM_02_02` (ZDRMEE, ZADSMEE) - `generatorAggregate` zamiast `storageAggregate`
  - `MEE_RNMB_01_02` (ZADSMEE) - `pfuCharacteristics[].p1` ... `p20` zamiast `qfuCharacteristics` i `percentOfGeneratedPower`
  - `MEE_aFRR_01_01`, `MEE_aFRR_01_02` (ZADSMEE) - `afrrConsumption`, `afrrGeneration` oraz `afrrReserve...` zamiast `affr...` i `secReserve...`
  - `MEE_OIO_01_01` (ZADSMEE) - nazwy atrybutów rozruchu autonomicznego zgodne ze specyfikacją API

## [1.0.0-alpha] - 2026-10-08

Wersja inicjalna

[Unreleased]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api-business-rules/compare/v1.0.0-alpha...HEAD
[1.0.0-alpha]: https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api-business-rules/releases/tag/v1.0.0-alpha
