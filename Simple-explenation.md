Planem jest zrobienie symulacji roznoszenia się epidemii, nie chodzi tu o byle jaki random walk, celem jest zrobienie symulacji, która bierze najróżniejsze, jakie tylko da się sobie wyobrazić zmienne pod uwagę.<br>
Wszystko co odpowiada za konfiguracje, nawet te najprostsze rzeczy, będą musiały być opisane w instrukcji każdej Class'y w folderze, a zmienne kryjące się pod nimi będą w folderze config znajdować się w folderze config_and_instructions/.<br>
<h5>Class'y:</h5><br>
<h6>Simulation, Person, Home, Day_Place (work/ school), Multi_people_place,<br>
Road, Blok, City,<br>
Bus, Shop, Galery, Park, Playgroud </h6>
W większości wszystko będzie się składało do tego jak chodzi Person czyli jego funkcji move() oraz kiedy będzie się zarażał,<br>
np.: jadąc samochodem nikt nie zarazi się od motocyklisty metr obok, ale w autobusie z chorym jadącym z tą samą prędkością już tak.<br>
Głównie te wszystkie class'y mają modelować życie w mieście, a Person w zależności od tego na terenie należącym do jakiego obiektu to.
Różni ludzie należą do tego samego domu/mieszkania ale dałbym opcje, która by wyłączała symulowanie poruszania się w domu osob, gdyż bardzo szybko wszyscy się zarażą, więc obiekt Home byłby podatny na status .infected jakiejkolwiek z osob, kiedy jedna osoba jest chora dom przyjmuje taki sam status, a kiedy
<br>
<h3>Działanie</h3><br>
<h5>Dzień w symulacji godziny (0-24)</h5><br>
<br>
Każda osoba ma generowany plan dnia, czyli obiekty gdzie ma być i ramy czasowe kiedy ma tam być:<br>
Tutaj godzina jest podzielona na 1000 czesci<br>

    self.day_plan = [[ self.home, (0, 7500)],  [ self.work, (8000, 16000)],
               [ shop_ls[3], (16500, 17000)],  [ self.home, (18000, 24000)]]

<br>
Symulacja będzie podzielona na tury, podczas każdej z nich:<br>
* sprawdza czy miejsce osoby pokrywa się z jej day_plan'em.<br>
⋅⋅⋅* jeżeli nie to liczy czas jaki zajmie jej dojście / dojechanie / autobus= t<br>
⋅⋅⋅⋅⋅⋅Jeżeli jedzie to ustawia swój status na 'w trasie' tym samym wyłączając się<br>
⋅⋅⋅⋅⋅⋅z symulacji jako że w samochodzie nikogo nie zarazi ani sama się nie zarazi<br>
⋅⋅⋅⋅⋅⋅Jeżeli idzie, albo jedzie autobusem, to nie jest wyłączona z symulacji jako,<br>
⋅⋅⋅⋅⋅⋅może się zarazić albo zarazić kogoś innego.<br>
<br>
-Kiedy upora się ze wszystkimi ludźmi to przechodzi do listy obiektów i dla każdego<br>
  przeprowadza trwającą %czas% symulacje zdefiniowaną dla każdego obiektu.<br>
  # self.symulation(%czas%) ? taki standard?<br>
<br>
<br>
<h3>obiekt.simulation(czas)</h3><br>
<br>
Każdy obiekt ma przypisane osoby, osoby które są w środku, np.: sklep ma pracowników i klientów<br>
Symulacja ma kierować tymi, którzy są w sklepie albo "obok", tzn.: jeżeli ktoś jest w sklepie<br>
to ten sklep powinien mieć opcje aby jak najlepiej modelować i kierować ludźmi.
