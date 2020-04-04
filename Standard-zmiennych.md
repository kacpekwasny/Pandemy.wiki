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

Załóżmy, ze pracujesz nad _**funkcja symulacji swojej class'y**_ i potrzebujesz jakoś zapamiętać dla każdej osoby jaki czas gdzieś spędziła, aby kontrolować czas po którym opuści to miejsce.<br>
Koniecznie potrzebujesz dodać do osoby jakiś atrybut!<br>
Teraz może się zrobić kiepsko jeżeli ktoś w innej klasie doda atrybut o takiej samej nazwie. **DLATEGO:** <br>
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
    >>> kacper.Day_Place_czas_na_przerwie
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    AttributeError: 'Person' object has no attribute 'Day_Place_czas_na_przerwie'

### Atrybuty
    ### koordynaty dla wszystkiego ###
    self.cords = (x, y)   # Sam środek

    ### jak coś zajmuje powierzchnię ###
    self.area = ((x1, x2), (y1, y2))