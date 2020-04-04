### Wstęp
Planem jest zrobienie symulacji roznoszenia się epidemii, nie chodzi tu o byle jaki random walk, celem jest zrobienie symulacji, która bierze najróżniejsze, jakie tylko da się sobie wyobrazić zmienne pod uwagę.<br>
<br>
Żeby móc konfigurować funkcje, szanse na zarażenie według danych jakie znajdziemy, odległość, czas po którym wirusy się rozpadają, czas wyzdrowienia, szanse na śmierć w zależności od wieku, czas inkubacji.<br>
Wszystko co odpowiada za konfiguracje, nawet te najprostsze rzeczy, będą musiały być opisane w instrukcji każdej Class'y w folderze, a zmienne kryjące się pod nimi będą w folderze config znajdować się w folderze config_and_instructions/.<br>

<h5>Class'y:</h5><br>
<h6>Simulation, Person, Home, Day_Place (work/ school), Multi_people_place,<br>
Road, Blok, City,<br>
Bus, Shop, Galery, Park, Playgroud </h6>

W większości wszystko będzie się składało do tego jak chodzi Person czyli jego funkcji ``Person.move()`` oraz kiedy będzie się zarażał, np.: jadąc samochodem nikt nie zarazi się od motocyklisty metr obok, ale w autobusie z chorym jadącym z tą samą prędkością już tak.<br>

Głównie te wszystkie class'y mają modelować życie w mieście / miastach / na peryferiach, a Person w zależności od tego na 
terenie należącym do jakiego _obiektu_ będzie kierowany przez ten _obiekt_ w jego `self.simulation()`.<br>
Jeżeli będziemyy chcieli symulować np.: listonosza, który nie będzie siedział w day_place, tylko jeździł i miał krótkie kontakty z ludźmi będzie kierowany przez coś innego na co nie mam pomysłu teraz to pisząc.

Różni ludzie należą do tego samego domu / mieszkania ale dałbym opcje, która by wyłączała symulowanie poruszania się w domu 
osób, gdyż bardzo szybko wszyscy się zarażą, więc obiekt Home byłby podatny na status `Person.infected` jakiejkolwiek z osób, kiedy jedna osoba jest chora wszyscy należący do domu przyjmują taki sam status kiedy wejdą do zakażonego domu.
<br>

### Działanie
#### Dzień w symulacji godziny (0-24)
Każda osoba ma generowany plan dnia, czyli obiekty gdzie ma być i ramy czasowe kiedy ma tam być:<br>
Tutaj godzina jest podzielona na 1000 części<br>

    self.day_plan = [[ self.home, (0, 7500)],  [ self.work, (8000, 16000)],
               [ shop_ls[3], (16500, 17000)],  [ self.home, (18000, 24000)]]

<br>
Symulacja będzie podzielona na tury, podczas każdej z nich:<br>

* sprawdza czy miejsce osoby pokrywa się z jej day_plan'em.<br>
  * Jeżeli nie to liczy czas jaki zajmie jej ``dojście / dojechanie / autobusem = t``<br>
    * Jeżeli jedzie transportem w którym nie może się zarazić albo zarazić innych to ustawia swój status na 'w trasie' tym 
      samym wyłączając się z symulacji na czas `` t `` i teleportując do celu gdzie włączy się do symulacji po minięciu czasu ``t``.    
    * Jeżeli idzie, albo jedzie autobusem, to nie jest wyłączona z symulacji jako, że może się zarazić albo zarazić kogoś innego.<br>
      W autobusie będzie symulowana przez ``Autobus.simulation()``
  * Jeżeli jest tam gdzie być powinna to będzie symulowana przez symulacje obiektu w którym się znajduje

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
