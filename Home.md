<h3>Zaawansowana symulacja epidemii.</h3>
Mamy rożne obiekty łączone w jedna całość przez obiekt Simulation,<br>
każdy obiekt ma swoje położenie, koordynaty (x, y), oba to float, zakładając jednostki to metry.<br>
Symulacja zaczyna się od tworzenia terenu, czyli największych rzeczy, oczywiście jest to uzależnione od ilości osób jaką tworzymy, ale można to wyłączyć aby stworzyć dużą powierzchnię i dużo budynków, ale bez proporcjonalnie dużej ilości osób, ale zwiększając promień zarażania.<br>
Wracając do kolejności generowania, po miastach generuje obrzeża potem bloki, day_palce (ogólne na praca/szkola itp.), domy,
wszystko zalezne od ludności, oczywiście można to skonfigurować.<br>
<br>
Generuje listy ludzi według rzeczywistej piramidy wieku. Przypisuje im day_palce, home, tworzy dzienne listy miejsc, czyli gdzie mają być w jakich godzinach. DO ROZWINIĘCIA<br>
Potem tworzy rodziny i generuje im domy albo mieszkania w blokach.<br>