### Zmienne konfiguracyjne <br>
będą znajdować się w osobnym folderze, co umożliwi łatwą konfigurację kiedy znajdziemy jakieś nowe, lepsze dane, albo dojdzie do jakiegoś odkrycia albo do symulacji innej epidemii.<br>
Plik Pandemy/ config_and_instructions/ config_%pyfilename% będzie zawierał rożne dict, nazwane nazwa_funkcji_dict.<br>
Przykład:<br>
- config_person.py:<br>
- - move_dict = {"chance_change_direction":0.3}<br>
<br>
Wypadałoby pewnie w samym kodzie dla wygody nadawać zmiennym krotsze nazwy<br>
chg_dire = move_dict["chance_change_direction"]<br>
<br>
<h3>Dodawanie atrybutów do innych class </h3><br>
Zalozmy, ze pracujesz nad _funkcja symulacji swojej class'y_ i potrzebujesz jakos zapamietac dla kazdej osoby jaki czas gdzies spedzila, aby kontrolowac czas po ktorym opóści to miejsce.<br>
Koniecznie potrzebujesz dodać do osoby jakis atrybut, Teraz moze sie zrobic kiepsko jezeli ktos w innej klasie doda atrybut o takiej samej nazwie.<br>
<h4>STANDARD:</h4>
<h5>self.%class_name%_%twoja_nazwa_zmiennej%</h5>
Staraj sie usuwać w miarę atrybuty, które już ci się nie przydadzą.<br>
Użyj:<br>
<br>
```python
delattr(self, %class_name%_%twoja_nazwa_zmiennej%)
```