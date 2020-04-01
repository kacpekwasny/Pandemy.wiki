Hospital:<br>
   ludzie nie poruszaja się, tylko czas mija dla nich, co dzien aktualizuje im sie status zarazenia, mają jakąś szanse <br>
   umrzeć w zależności od wieku i ewentualnej przynależności do grupy wysokiego ryzyka. Istnieje jednak jakaś szansa, <br>
   zarażenia lekarzy, która oczywiście będzie do zmiany w plikach konfiguracyjnych<br>
   np.: config_hospital={"infect_staff":"0.3"} # Musi być opisana w instrukcji, że kazdy z personelu ma szanse na <br>
   zakonczenie dnia pracy z statusem self.infected = True<br>
<br>
Bus:<br>
   Autobus, trasa skladajaca sie z [Road, Road, Road] oczywiscie musza sie stykac koncami te drogi<br>
<br>
anonim:<br>
   w jakiejś class musi znajdować się funkcja (moze self.navigate(dest=(x, y))) Bierze: x, y celu, a zwraca listę dróg, po<br> których idąc po kolei będzie się   <br>
   dochodziło do celu<br>