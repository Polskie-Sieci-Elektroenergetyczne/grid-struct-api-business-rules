[⬅ Powrót do spisu treści](../README.md#table-of-contents)

# [Reguły walidacji komunikatu ZADRZWE]

| Kod reguły | Opis | kod atrybutu/ów którego /ych dotyczy reguła | Nazwa atrybutu PWDS |
|---|---|---|---|
| **ZWE_CD_00_01** | **Komunikat powinien zawierać tylko te grupy parametrów, które mają być zaktualizowane.** | N/A | N/A |
| **ZWE_CD_00_02** | **W ramach każdej aktualizowanej grupy parametrów ZWE, komunikat powinien zawierać wszystkie atrybuty oznaczone jako wymagane.<br><br>System nie pozwala na utworzenie zgłoszenia ZWE, w przypadku, gdy komunikat nie zawiera wymaganych atrybutów w ramach aktualizowanych grup parametrów ZWE.** <span style="color: #c9372c">**Zwracany jest komunikat o braku wymaganych parametrów.**</span> | N/A | N/A |
| **ZWE_DI_01_01** | Struktura komunikatu ZWE będącego Elektrownią Szczytowo-Pompową, powinna zawierać dodatkowo parametr:<br><br>&nbsp;&nbsp;• Rozruch autonomiczny<br><br>System nie pozwala na utworzenie zgłoszenia ZWE, w przypadku, gdy nie przesłano w\\w parametru. <span style="color: #c9372c">**Zwracany jest komunikat: "Brak wymaganych parametrów".**</span> | facilityRegistrationIdentification<br><br>isEsp<br><br>autonomousStartAbility | Dane identyfikacyjne<br><br>Typ ESP<br><br>Rozruch autonomiczny |
