<h3>Hospital:</h3><br>
   ludzie nie poruszaja się, tylko czas mija dla nich, co dzien aktualizuje im sie status zarazenia, mają jakąś szanse <br>
   umrzeć w zależności od wieku i ewentualnej przynależności do grupy wysokiego ryzyka. Istnieje jednak jakaś szansa, <br>
   zarażenia lekarzy, która oczywiście będzie do zmiany w plikach konfiguracyjnych<br>
   np.: config_hospital={"infect_staff":"0.3"} # Musi być opisana w instrukcji, że kazdy z personelu ma szanse na <br>
   zakonczenie dnia pracy z statusem self.infected = True<br>
<br>
<h3>Bus:</h3><br>
   Autobus, trasa skladajaca sie z [Road, Road, Road] oczywiscie musza sie stykac koncami te drogi<br>
<br>
<br>
<br>
Nie wiem gdzie ale gdzieś muszą pojść te funkcje: <br>
<h3>None:</h3><br>
   Bierze: x, y celu, a zwraca listę dróg, po<br>
   których idąc po kolei będzie się<br>
   dochodziło do celu<br>
<br>
   robi samochod, wszyscy w samochodzie sa zarazani, maja wspolny status.infected<br>
