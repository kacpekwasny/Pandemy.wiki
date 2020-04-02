<h3>Wstęp</h3>
Symulacja ma za zadanie modelować zachowanie ludzi, sposoby przemieszczania się mas, <br>
właściwie to wszystkich zachowań w trakcie których może dojść do zarażenia. Rozkładając to na<br>
mniejsze czynniki, jak siedzenie w pracy, w domu, spacery, sklepy, galerie, koncerty, jazda autobusem itd.<br>
<br>
<h3>Przykłady i opisy</h3>
Głównie należy się skupić na poprawnym symulowaniu czasu, który spędza się z innymi.<br>
Czyli.: <br>
Szkoła -  składa się średnio z 7 lekcji i 6 przerw, ale to nie jest 7*45 + 6*10 minut łażenia ramię w ramię<br>
tylko, samo 60 minut ścisku i symulacji reszta czasu się spędza bez symulacji.
<br>
Praca - ile czasu spędza się siedząc, ile łażąc. Każdy należący do tej pracy podczas 8-16 albo 9-17<br>
będzie wstawał i siadał przypadkowo co jakieś okresy czasu. Kiedy będzie stał i chodził to będzie brał udział w symulacji zarażania.<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
!#! skoro tyle czasu siedzą mogło by być, że zarażają osobę z ławki, więc po szkole każdego dnia ich wspólny status się aktualizuje albo obaj chorzy albo zdrowi, albo robić 10 min random walk po korytarzu i potem aktualizuje się wspólny status.
!#! To może w takim razie będzie tak że każdy Day_Place będzie miało funkcje, która będzie dawała odpowiednie atrybuty swoim użytkownikom
Class Day_Place:<br>
	pass<br>
Class School(Day_Place):<br>
	def make_teacher(person):<br>
		person.time_in_day_place = <br>
<br>