Planem jest zrobienie symulacji roznoszenia się epidemii, nie chodzi tu o byle jaki random walk, celem jest zrobienie symulacji, która bierze najróżniejsze, jakie tylko da się sobie wyobrazić zmienne pod uwagę. Wszystko co odpowiada za konfiguracje, nawet te najprostsze rzeczy, będą musiały być opisane w instrukcji każdej Class'y w folderze, a zmienne kryjące się pod nimi będą w folderze config znajdować się w folderze instructions/.
Class'y:
Simulation, Person, Home, Day_Place (work/ school), Road, Blok, City,
W większości wszystko będzie się składało do tego jak chodzi Person czyli jego funkcji move() oraz kiedy będzie się zarażał,
np.: jadąc samochodem nikt nie zarazi się od motocyklisty metr obok, ale w autobusie z chorym jadącym z tą samą prędkością już tak.
Głównie te wszytkie class'y mają modelować życie w mieście, a Person w zaleznosci od tego gdzie bedzie na 'planszy' bedzie przyjmował różne własności.
Różni ludzie należą do tego samego domu/mieszkania ale dałbym opcje, która by wyłączała symulowanie poruszania się w domu osob, gdyż bardzo szybko wszyscy się zarażą, więc obiekt Home byłby podatny na status .infected jakiejkolwiek z osob, kiedy jedna osoba jest chora dom przyjmuje taki sam status, a kiedy
<br>
<h3>Działanie</h3><br>
<h5>Dzień w symulacji godziny (0-24)</h5><br>
<br>
Każda osoba ma generowany plan dnia, czyli obiekty gdzie ma być i ramy czasowe kiedy ma tam być:<br>
Tutaj godzina jest podzielona na 1000 czesci<br>

    self.day_plan = [ [ self.home, (0, 7500)],  [ self.work, (8000, 16000)],
                [ shop_ls[3], (16500, 17000)],  [ self.home, (18000, 24000)] ]