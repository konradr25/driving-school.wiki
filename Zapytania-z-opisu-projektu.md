* Pobranie informacji o dyrektorach wszystkich biur firmy:  
`SELECT o.*, p.* FROM oddzialy as o LEFT JOIN pracownicy as p ON o.OddzialID=p.OddzialID`

* Pobranie wszystkich oddziałów dla danego miasta:  
`SELECT * FROM oddzialy WHERE Miasto='Warszawa'`

* Pobranie informacji o średnim wynagrodzeniu poszczególnych stanowisk dla wybranego zakresu lat:  
`SELECT s.Nazwa, AVG(w.Kwota) as "SrednieWynagrodzenie" FROM wynagrodzenia as w LEFT JOIN stanowiska as s ON w.StanowiskoID=s.StanowiskoID WHERE w.Data >= '2014' AND w.Data <= '2016' GROUP BY w.StanowiskoID`

* Plan pracy (lekcje, spotkania, …) określonego instruktora w zadanym tygodniu:  
`SELECT * FROM rezerwacje WHERE DataGodzinaOd >= '2016-01-10 00:00:00' AND DataGodzinaDo <= '2016-01-17 23:59:59' AND InstruktorID=1`  

* Szczegółowe informacje o rozmowach z klientem przeprowadzonych przez zdanego instruktora:  
`SELECT * FROM rezerwacje WHERE Typ='spotkanie' AND KlientID=1 AND InstruktorID=1`

* Liczbę klientów (obecnych/byłych) dla zadanego biura z podziałem na kobiety oraz mężczyzn:  
`SELECT CzyObecny, Plec, COUNT(*) as "LiczbaKlientow" FROM klienci WHERE OddzialID=1 GROUP BY CzyObecny, Plec`

* Informacje o instruktorach zbliżających się do wieku emerytalnego:  
`SELECT * FROM pracownicy WHERE StanowiskoID=2 AND DataUrodzenia <= (NOW() - INTERVAL 67 YEAR)`

* Informacje o samochodach dostępnych w zadanym tygodniu:
`SELECT s.*, r.RezerwacjaID FROM samochody as s LEFT JOIN rezerwacje as r ON s.SamochodID=r.SamochodID AND r.DataGodzinaOd >= '2016-01-10 00:00:00' AND DataGodzinaDo <= '2016-01-17 23:59:59' WHERE r.RezerwacjaID IS NULL`

* Informacje o samochodach wymagających naprawy:  
`SELECT * FROM samochody WHERE CzyUszkodzony=1`

* Informacje o samochodach, dla których zbliża się przegląd okresowy (ostatni przegląd 11 miesięcy temu):  
`SELECT s.* FROM samochody as s LEFT JOIN rezerwacje as r ON s.SamochodID=r.SamochodID AND r.Typ='przegląd' AND  r.DataGodzinaOd >= (NOW() - INTERVAL 11 MONTH) WHERE r.RezerwacjaID IS NULL`

* Informacje o średniej zdawalności w kolejnych miesiącach dla zadanego zakresu lat:  
`(później dodam)`

* Informacje o średnim przebiegu samochodu w trakcie godziny lekcyjnej:  
`SELECT AVG(l.Przebieg) as "ŚredniPrzebiegNaLekcję" from rezerwacje as r LEFT JOIN liczniki as l ON r.LicznikID=l.LicznikID WHERE r.Typ='lekcja'`

* Informacje o liczbie pracowników administracyjnych w każdym z biur firmy:  
`SELECT *, (SELECT COUNT(*) FROM pracownicy WHERE StanowiskoID=4 AND OddzialID=o.OddzialID) as "LiczbaPracAdm" FROM oddzialy as o`