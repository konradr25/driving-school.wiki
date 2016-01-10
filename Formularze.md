# Stanowiska
Formularz z nazwą stanowiska i aktualnym wynagrodzeniem.

# Oddziały
Poza zwykłym formularzem ze wszystkimi danymi oddziału, będzie lista rozwijana z dyrektorami, którzy jeszcze nie mają przypisanego oddziału, którym zarządzają. Dzięki temu dany oddział będzie miał jednocześnie tylko jednego dyrektora:  
`SELECT * FROM pracownicy WHERE Typ='dyrektor' AND OddzialID IS NULL`  

Po wybraniu dyrektora z listy robimy update w tabeli z pracownikami:  
`UPDATE pracownicy SET OddzialID={id_oddziału} WHERE PracownikID={id_wybranego_dyrektora}`

# Pracownicy
Zwykły formularz z danymi. Pole "stanowisko" powinno być listą rozwijaną z dostępnymi stanowiskami:  
`SELECT * FROM stanowiska`  
Jeżeli wybierzemy instruktora lub starszego instruktora, pojawia się lista rozwijana z samochodami, które nie są jeszcze do nikogo przypisane:  
`SELECT * FROM samochody WHERE InstruktorID IS NULL`

# Egzaminy
Typ: teoretyczny, praktyczny.
Listy rozwijane: Rodzaj, Klient, Instruktor (może być puste), Ośrodek.

# Rezerwacje
Po wyborze typu rezerwacji pojawiają się odpowiednie pola (lub blokują te, które nie występują w danym typie rezerwacji):  
* Lekcja: licznik, samochód, instruktor, klient
* Spotkanie: instruktor, klient
* Prywatna: licznik, samochód, instruktor
* Naprawa: notatka, licznik, samochód, instruktor, warsztat
* Przegląd: licznik, samochód, instruktor, warsztat

# Klienci
Zwykły formularz z danymi jak w bazie.

# Samochody
Zwykły formularz z danymi jak w bazie.

# Warsztaty
Zwykły formularz z danymi jak w bazie.

# Ośrodki
Zwykły formularz z danymi jak w bazie.

# Ubezpieczyciele
Zwykły formularz z danymi jak w bazie.

# Umiejętności
Zwykły formularz z danymi jak w bazie.