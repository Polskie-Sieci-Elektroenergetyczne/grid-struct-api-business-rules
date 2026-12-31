# grid-struct-api-business-rules

W tym repozytorium znajdują się definicje reguł walidacji dla API danych strukturalnych. 

Specyfikacja API dla danych strukturalnych znajduje się w repozytorium [../grid-struct-api](https://github.com/Polskie-Sieci-Elektroenergetyczne/grid-struct-api)

## Table of contents

### Reguły biznesowe komunikatów

| Komunikat | Kod |
|---|---|
| [Zgłoszenie aktualizacji Sumy MWE A w podziale na węzły](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20Sumy%20MWE%20A%20w%20podziale%20na%20w%C4%99z%C5%82y.md) | ZASMWEA |
| [Zgłoszenie aktualizacji danych strukturalnych Baterii kondensatorów](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Baterii%20kondensator%C3%B3w.md) | ZADSBK |
| [Zgłoszenie aktualizacji danych strukturalnych Dławika kompensacyjnego](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20D%C5%82awika%20kompensacyjnego.md) | ZADSDK |
| [Zgłoszenie aktualizacji danych strukturalnych Filtra](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Filtra.md) | ZADSF |
| [Zgłoszenie aktualizacji danych strukturalnych Linii elektroenergetycznej](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Linii%20elektroenergetycznej.md) | ZADSLE |
| [Zgłoszenie aktualizacji danych strukturalnych Linii wyprowadzenia](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Linii%20wyprowadzenia.md) | ZADSLWM |
| [Zgłoszenie aktualizacji danych strukturalnych Pola z jego wyposażeniem](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Pola%20z%20jego%20wyposa%C5%BCeniem.md) | ZADSPzW |
| [Zgłoszenie aktualizacji danych strukturalnych Rozdzielni](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Rozdzielni.md) | ZADSR |
| [Zgłoszenie aktualizacji danych strukturalnych Sprzęgła](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Sprz%C4%99g%C5%82a.md) | ZADSSP |
| [Zgłoszenie aktualizacji danych strukturalnych Stacji](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Stacji.md) | ZADSSE |
| [Zgłoszenie aktualizacji danych strukturalnych Szyny](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Szyny.md) | ZADSSZ |
| [Zgłoszenie aktualizacji danych strukturalnych Transformatora](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20Transformatora.md) | ZADST |
| [Zgłoszenie danych rejestracyjnych Baterii kondensatorów](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Baterii%20kondensator%C3%B3w.md) | ZDRBK |
| [Zgłoszenie danych rejestracyjnych Dławika kompensacyjnego](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20D%C5%82awika%20kompensacyjnego.md) | ZDRDK |
| [Zgłoszenie danych rejestracyjnych Filtra](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Filtra.md) | ZDRF |
| [Zgłoszenie danych rejestracyjnych Linii elektroenergetycznej](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Linii%20elektroenergetycznej.md) | ZDRLE |
| [Zgłoszenie danych rejestracyjnych Linii wyprowadzenia mocy](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Linii%20wyprowadzenia%20mocy.md) | ZDRLWM |
| [Zgłoszenie danych rejestracyjnych Pola z jego wyposażeniem](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Pola%20z%20jego%20wyposa%C5%BCeniem.md) | ZDRPzW |
| [Zgłoszenie danych rejestracyjnych Rozdzielni](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Rozdzielni.md) | ZDRR |
| [Zgłoszenie danych rejestracyjnych Sprzęgła](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Sprz%C4%99g%C5%82a.md) | ZDRSP |
| [Zgłoszenie danych rejestracyjnych Stacji](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Stacji.md) | ZDRSE |
| [Zgłoszenie danych rejestracyjnych Szyny](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Szyny.md) | ZDRSZ |
| [Zgłoszenie danych rejestracyjnych Transformatora](doc/Regu%C5%82y%20biznesowe%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20Transformatora.md) | ZDRT |

### Reguły walidacji komunikatów

| Komunikat | Kod |
|---|---|
| [Zgłoszenie aktualizacji danych rejestracyjnych ZWE](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20rejestracyjnych%20ZWE.md) | ZADRZWE |
| [Zgłoszenie aktualizacji danych strukturalnych MEE](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20MEE.md) | ZADSMEE |
| [Zgłoszenie aktualizacji danych strukturalnych MWE](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20aktualizacji%20danych%20strukturalnych%20MWE.md) | ZADSMWE |
| [Zgłoszenie danych rejestracyjnych MWE](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20MWE.md) | ZDRMWE |
| [Zgłoszenie danych rejestracyjnych ZWE](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20ZWE.md) | ZDRZWE |
| [Zgłoszenie danych rejestracyjnych danych MEE](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20danych%20rejestracyjnych%20danych%20MEE.md) | ZDRMEE |
| [Zgłoszenie rejestracji Sumy MWE A w podziale na węzły](doc/Regu%C5%82y%20walidacji%20komunikatu%20Zg%C5%82oszenie%20rejestracji%20Sumy%20MWE%20A%20w%20podziale%20na%20w%C4%99z%C5%82y.md) | ZRSMWEA |




