Zmienne konfiguracyjne będą znajdować się w osobnym folderze, co umożliwi łatwą konfigurację kiedy znajdziemy jakieś nowe, lepsze dane, albo dojdzie do jakiegoś odkrycia albo do symulacji innej epidemii.
Plik Pandemy/ config_and_instructions/ config_%pyfilename%
będzie zawierał rożne dict, nazwane nazwa_funkcji_dict.
Przykład:
  config_person.py:
    move_dict = {"chance_change_direction":}

Wypadałoby pewnie w samym kodzie dla wygody nadawać zmiennym krotsze nazwy
chg_dire = move_dict["chance_change_direction"]