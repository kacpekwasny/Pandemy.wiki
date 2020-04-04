### Zmienne konfiguracyjne <br>
będą znajdować się w osobnym folderze, co umożliwi łatwą konfigurację kiedy znajdziemy jakieś nowe, lepsze dane, albo dojdzie do jakiegoś odkrycia albo do symulacji innej epidemii.<br>
Plik Pandemy/ config_and_instructions/ config_%pyfilename% będzie zawierał rożne dict, nazwane nazwa_funkcji_dict.<br>
Przykład:<br>

- config_person.py:<br>
 ```move_dict = {"chance_change_direction":0.3}```
<br>
Wypadałoby pewnie w samym kodzie dla wygody nadawać zmiennym krotsze nazwy<br>

```chg_dire = move_dict["chance_change_direction"]```
<br>

### Dodawanie atrybutów do innych class<br>

Zalozmy, ze pracujesz nad _funkcja symulacji swojej class'y_ i potrzebujesz jakos zapamietac dla kazdej osoby jaki czas gdzies spedzila, aby kontrolowac czas po ktorym opóści to miejsce.<br>
Koniecznie potrzebujesz dodać do osoby jakis atrybut, Teraz moze sie zrobic kiepsko jezeli ktos w innej klasie doda atrybut o takiej samej nazwie.<br>
<h4>STANDARD:</h4>

``class_object.'your_class_name'_'twoja_nazwa_zmiennej'`` <br>

Example:<br>

    >>> kacper = Person({"age":17, "death_chance":1, "home":home_ls[122]})
    >>> kacper.Day_Place_czas_przerwy = 12
    >>> kacper.Day_Place_czas_na_przerwie
    >>> 12


Staraj sie usuwać w miarę atrybuty, które już ci się nie przydadzą.<br>

Użyj: ``delattr(self, " %class_name%_%twoja_nazwa_zmiennej% ")``
<br>

    >>> delattr(kacper, "Day_Place_czas_na_przerwie")
