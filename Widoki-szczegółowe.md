# Ośrodek
`SELECT * FROM oddzialy WHERE OddzialID={id_oddziału}`  
Może być lista pracowników z podziałem na stanowiska: Dyrektor, Instruktorzy, Starsi instruktorzy, Pracownicy administracyjni. Sortowanie wg nazwiska. Zapytanie zwróci wszystkich pracowników przypisanych do oddziału, później trzeba przefiltrować po typie już w Javie:  
`SELECT * FROM pracownicy WHERE OddzialID={id_oddziału}`

# Pracownicy
## Lista
Tutaj, oprócz listy pracowników (Imię, Nazwisko, Stanowisko), powinien znaleźć się przycisk "Wypłać wynagrodzenia", który robi coś takiego dla każdego z pracowników w bazie:  
`INSERT INTO wynagrodzenia (Data, Kwota, StanowiskoID, PracownikID)
SELECT NOW(), s.Wynagrodzenie, p.StanowiskoID, p.PracownikID FROM pracownicy as p LEFT JOIN stanowiska as s ON p.StanowiskoID=s.StanowiskoID`

## Dane pracownika  
`SELECT * FROM pracownicy WHERE PracownikID={id_pracownika}`

# Klient
Tutaj wypadałoby dodać zakładki.
## Dane osobowe klienta wraz z notatką z rozmowy wstępnej
`SELECT * FROM klienci WHERE KlientID={id_klienta}`
## Umiejętności
Checkboxy z możliwymi umiejętnościami. Zaznaczone te, które są zaliczone:  
`SELECT u.Opis, IF(uk.UmiejetnoscKlientaID IS NULL, 0, 1) as "Zaliczone" FROM umiejetnosci as u LEFT JOIN umiejetnosci_klientow as uk ON u.UmiejetnoscID=uk.UmiejetnoscID AND uk.KlientID={id_klienta}`
## Egzaminy
Lista egzaminów danego klienta z możliwością przejścia do szczegółów egzaminu:  
`SELECT * FROM egzaminy WHERE KlientID={id_klienta}`

# Egzamin
Dane egzaminu. Przyda się tutaj taki mini formularz: checkbox "Zdany/Nie zdany" i jeśli jest nie zdany, to pojawia się pole tekstowe na opis. Później update:  
`UPDATE egzaminy SET CzyZdany={1 lub 0}, Notatka={'treść' lub NULL}`

# Rezerwacja
Wyświetlanie danych rezerwacji.  
## Spotkanie
Dodatkowe pole na opis rozmowy wstępnej.
## Lekcja
Po każdej lekcji instruktor ma obowiązek spisać, ile przejechał i ile zużył paliwa (w profesjonalnym systemie zapisywałby to jakiś automat).  
Dodatkowe pole na przebieg i paliwo (float). Po kliknięciu "Zapisz", najpierw dodajemy licznik do bazy:  
`INSERT INTO liczniki (Przebieg, Paliwo, SamochodID) VALUES ({przebieg}, {paliwo}, {id_samochodu})`  
zapamiętujemy ID wstawionego wiersza, a później dopiero zapisujemy dane lekcji:  
`UPDATE rezerwacje SET LicznikID={id_licznika} WHERE RezerwacjaID={id_rezerwacji}`