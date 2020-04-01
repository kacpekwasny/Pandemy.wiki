Hospital:
  # ludzie nie poruszaja się, tylko czas mija dla nich, co dzien aktualizuje im sie status zarazenia, mają jakąś szanse 
  # umrzeć w zależności od wieku i ewentualnej przynależności do grupy wysokiego ryzyka. Istnieje jednak jakaś szansa, 
  # zarażenia lekarzy, która oczywiście będzie do zmiany w plikach konfiguracyjnych
  # np.: config_hospital={"infect_staff":"0.3"} # Musi być opisana w instrukcji, że kazdy z personelu ma szanse na 
  # zakonczenie dnia pracy z statusem self.infected = True

Bus:
  # Autobus, trasa skladajaca sie z [Road, Road, Road] oczywiscie musza sie stykac koncami te drogi

anonim:
  # w jakiejś class musi znajdować się funkcja (moze self.navigate(dest=(x, y))) Bierze: x, y celu, a zwraca listę dróg, po których idąc po kolei będzie się   
  # dochodziło do celu