* Pobranie informacji o dyrektorach wszystkich biur firmy:  
`SELECT o.*, p.* FROM oddzialy as o LEFT JOIN pracownicy as p ON o.OddzialID=p.OddzialID`

* Pobranie wszystkich oddziałów dla danego miasta:  
`SELECT o.* FROM oddzialy as o WHERE o.Miasto='Warszawa'`

* Pobranie informacji o średnim wynagrodzeniu poszczególnych stanowisk dla wybranego zakresu lat:  
`SELECT s.Nazwa, AVG(w.Kwota) as "SrednieWynagrodzenie" FROM wynagrodzenia as w LEFT JOIN stanowiska as s ON w.StanowiskoID=s.StanowiskoID WHERE w.Data >= '2014' AND w.Data <= '2016' GROUP BY w.StanowiskoID`

* Plan pracy (lekcje, spotkania, …) określonego instruktora w zadanym tygodniu:  
`(będzie później)`

* Szczegółowe informacje o rozmowach z klientem przeprowadzonych przez zdanego instruktora


* Liczbę klientów (obecnych/byłych) dla zadanego biura z podziałem na kobiety oraz mężczyzn
* Informacje o instruktorach zbliżających się do wieku emerytalnego
* Informacje o samochodach dostępnych w zadanym tygodniu
* Informacje o samochodach wymagających naprawy
* Informacje o samochodach, dla których zbliża się przegląd okresowy
* Informacje o średniej zdawalności w kolejnych miesiącach dla zadanego zakresu lat
* Informacje o średnim przebiegu samochodu w trakcie godziny lekcyjnej
* Informacje o liczbie pracowników administracyjnych w każdym z biur firmy
