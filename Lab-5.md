Aby uruchomić program, należy pobrać paczki "anro_lab5_pd" oraz "lab5_interfaces" do swojego środowiska roboczego, po czym zbudować je za pomocą dwóch komend "colcon build --symlink-install --packages-select nazwa paczki". Należy też wprowadzić komendę ". install/setup.bash" w każdym uruchomionym terminalu. Paczkę z wizualizatorem RVIZ uruchamiamy przez "ros2 launch anro_lab5_pd movable.xacro.launch.py".

Węzeł rozwiązujący zagadnienie kinematyki odwrotnej uruchamiamy w osobnym terminalu poprzez komendę "ros2 run anro_lab5_pd ikinPublisher". Aby zadać dla niego pewne położenia końcówki do rozwiązania OZK posługujemy się węzłem oint z poprzedniego zadania. Uruchamiamy serwer poprzez "ros2 run anro_lab5_pd ointService" i klienta przez "ros2 run anro_lab5_pd ointClient *długość_1* *długość_2* *czas_nadawania* *ellipse/rectangle*". Dla kształtów elipsy i kwadratu sprawdzane jest w każdym kroku rysowania, czy obecna pozycja ointa znajduje się w przestrzeni osiągalnej robota i zależnie od tego przybiera kolor zielony (jest w przestrzeni) lub czerwony (pozycja nieosiągalna).

Prostokąt i elipsa w przestrzeni osiągalnej:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/dozwolony%20prostok%C4%85t.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/dozwolona%20elipsa.png)

Prostokąt i elipsa w przestrzeni nieosiągalnej:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/niedozwolony%20prostok%C4%85t.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/niedozwolona%20elipsa.png)

Nasz dotychczasowy manipulator składał się z nieruchomej bazy, dwóch członów i bardzo krótkiego narzędzia na końcu drugiego członu. Pierwszy człon poruszał się liniowo w górę i w dół bazy, a drugi człon obracał się wokół pierwszego. Narzędzie podobnie jak drugi człon mogło obracać się lewo i prawo, jednak w tym zadaniu narzędzie z założenia jest ignorowane, ponieważ interesuje nas wyłącznie położenie końca manipulatora w zadanej pozycji. Skutkuje to tym, że dysponujemy wyłącznie dwoma stopniami swobody i przestrzenią roboczą w postaci powierzchni walca. Z tego powodu postanowiliśmy, że dostawimy trzeci człon na końcu drugiego, który będzie poruszał się jak dotychczasowe narzędzie, jednak będzie z założenia zauważalnie dłuższy i naszym zadaniem będzie umieszczenie końcówki tego trzeciego członu w zadanej pozycji.

Węzeł IKIN przyjmuje do siebie pozycję PoseStamped z tematu "oint_pose",odczytuje współrzędne (x,y,z) zadane i wykonuje obliczenia. W równaniach, które powstały na zasadzie porównania wzorów z macierzy DH ze współrzędnymi wyjściowymi, kalkulowane są wartości na stawach manipulatora, które musi przyjąć, aby manipulator przyjął żądaną pozycję. Wyniki publikowane są na temacie "joint_states", skąd trafiają do "robot_description_node" i finalnie do RVIZa.

Macierz transformacji z układu bazowego do układu w końcówce manipulatora (ostatnia kolumna kolumną równań):
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/MPJ.png)

Graf systemu (przekazywanie PoseStamped z oint_pose do IKINa oraz publikowanie JointState z joint_states z IKINa do robot_description):
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/graf.png)

Poniżej prezentacja przebiegów zmiennych dla pozycji prostokątnych i elipsoidalnych:
- prostokąt (mniej więcej połowa przebiegu była na czerwonym tle, stąd przebiegi czasowo stałe),
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/prostok%C4%85t%20bez%20pose.png)

- prostokąt na tle pozycji z PoseStamped,
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/prostok%C4%85t%20z%20pose.png)

- elipsa (mniej więcej połowa przebiegu była na czerwonym tle, stąd przebiegi czasowo stałe),
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/elipsa%20bez%20pose.png)

- elipsa na tle pozycji z PoseStamped.
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_5/elipsa%20z%20pose.png)


