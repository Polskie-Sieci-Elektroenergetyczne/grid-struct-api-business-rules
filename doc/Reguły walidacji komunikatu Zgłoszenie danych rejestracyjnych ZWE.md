[⬅ Powrót do spisu treści](../README.md#table-of-contents)

# [Reguły walidacji komunikatu ZDRZWE]

| Kod reguły | Opis | kod atrybutu/ów którego/ych dotyczy reguła | Nazwa atrybutu PWDS |
|---|---|---|---|
| **ZWE_CD_00_01** | **Komunikat powinien zawierać wszystkie grupy parametrów zgodnie ze strukturą komunikatu Zgłoszenie danych rejestracyjnych ZWE<br><br>System nie pozwala na utworzenie zgłoszenia rejestracji danych ZWE, w przypadku, gdy nie przesłano wszystkich sekcji zgłoszenia danych rejestracyjnych ZWE.** <span style="color: #c9372c">**Zwracany jest komunikat: "Niepoprawna struktura komunikatu".**</span> | N/A | N/A |
| **ZWE_DI_01_01** | Struktura komunikatu ZWE będącego Elektrownią Szczytowo-Pompową, powinna zawierać dodatkowo parametr:<br><br>&nbsp;&nbsp;• Rozruch autonomiczny<br><br>System nie pozwala na utworzenie zgłoszenia ZWE, w przypadku, gdy nie przesłano w\\w parametru. <span style="color: #c9372c">**Zwracany jest komunikat: "Brak wymaganych parametrów".**</span> | facilityRegistrationIdentification<br><br>isEsp<br><br>autonomousStartAbility | Dane identyfikacyjne<br><br>Typ ESP<br><br>Rozruch autonomiczny |
