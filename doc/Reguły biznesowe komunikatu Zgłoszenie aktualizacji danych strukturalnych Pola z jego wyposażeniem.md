[⬅ Powrót do spisu treści](../README.md#table-of-contents)

# [Reguły biznesowe komunikatu ZADSPzW]

| Kod reguły | Opis | kod atrybutu/ów którego/ych dotyczy reguła | Nazwa atrybutu PWDS |
|---|---|---|---|
| **PzW_CD_00_01** | **Komunikat powinien zawierać tylko te grupy parametrów, które mają być zaktualizowane.** | N/A | N/A |
| **PzW_CD_00_02** | **W ramach każdej aktualizowanej grupy parametrów pola z wyposażeniem, komunikat powinien zawierać wszystkie atrybuty oznaczone jako wymagane.<br><br>System nie pozwala na utworzenie zgłoszenia pola z wyposażeniem, w przypadku, gdy komunikat nie zawiera wymaganych atrybutów w ramach aktualizowanych grup parametrów pola z wyposażeniem.** <span style="color: #c9372c">**Zwracany jest komunikat o braku wymaganych parametrów.**</span> | N/A | N/A |
| **PzW_DI_01_01** | Numer Pola powinien być unikalny w ramach danej Rozdzielni.<br><br>System nie pozwala utworzyć zgłoszenia w przypadku gdy numer Pola nie jest unikalny w ramach danej Rozdzielni, zwracany jest komunikat: <span style="color: #c9372c">**"Wybrana rozdzielnia zawiera już pole o wybranym numerze".**</span> | basicData<br><br>bayNo | *Numer Pola* |
