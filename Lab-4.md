Aby uruchomić program, należy pobrać paczki "anro_lab4_pd" oraz "lab4_interfaces" do swojego środowiska roboczego, po czym zbudować je za pomocą dwóch komend "colcon build --symlink-install --packages-select *nazwa paczki*". Należy też wprowadzić komendę ". install/setup.bash" w każdym uruchomionym terminalu. Paczkę z wizualizatorem RVIZ uruchamiamy przez "ros2 launch anro_lab4_pd movable.xacro.launch.py".

Aby uruchomić węzły interpolujące ruch, należy w środowisku roboczym wprowadzić komendę "ros2 run anro_lab4_pd *nazwa węzła*", gdzie:
- w przypadku przestrzeni konfiguracyjnej (jint) należy wprowadzić do jednego terminala "jintService", a do drugiego "jintClient *parametry*", gdzie klient jinta przyjmuje 5 parametrów: joint1 (od 0 do -1), joint2 (od -pi do pi), joint3 (od -pi do pi), czas (>0) i metoda ("linear"/"polynomial");
- w przypadku przestrzeni operacyjnej (oint) należy wprowadzić do jednego terminala "ointService", a do drugiego "ointClient *parametry*", gdzie klient ointa przyjmuje 8 parametrów: położenie xyz (3 floaty), orientacja rpy(3 floaty), czas (>0) i metoda ("linear"/"polynomial").

Oba węzły interpolują ze stałą częstotliwością 20Hz.

Serwisy obu przestrzeni pobierają dane od odpowiadających klientów, po czym zależnie od wybranej opcji obliczają, jakie kolejne pozycje powinien przyjmować robot / układ współrzędnych i pozycje te publikuje na odpowiednim temacie: jint na joint_states, oint na pose_stamped. W celu zaznaczenia trasy interpolacji markerem w przypadku jinta posłużyliśmy się funkcjami KDL_DKIN, które wzięliśmy z poprzedniego laboratorium, ponieważ marker przyjmuje informacje z tematu pose_stamped. Funkcje KDL-owskie pozwoliły nam na przełożenie informacji z joint_states na pose_stamped dla markera i odpowiednio zaznaczać położenie końcówki.

1. Interpolacja liniowa:
Aby wyznaczyć kolejne pozycje interpolacji liniowej należy znać pozycję początkową i końcową i ilość dostępnych kroków interpolacji (ilość kroków = czas * częstotliwość). Ponieważ w każdym kroku chcemy, aby pozycja końcówki robota albo układu współrzędnych zmieniała się o tyle samo w każdym kroku, wystarczy podzielić potrzebny do pokonania dystans i w każdym kroku publikować pozycję o krok dalszą.

2. Interpolacja wielomianowa:
Podobnie, jak w przypadku liniowym musimy znać pozycję początkową i końcową oraz czas, jakim dysponujemy do pokonania dystansu (ilość kroków). Położenie końcówki / układu współrzędnych chcemy interpolować funkcją trzeciego stopnia taką, aby prędkość (funkcja kwadratowa będąca pochodną funkcji położenia) była równa 0 w chwili 0 i w chwili kończącej ruch. Po wykonaniu obliczeń otrzymujemy, że funkcja, jakiej poszukujemy, jest postaci ax^3+bx^2, gdzie:
- a = -2*dystans/(ilość_kroków)^3;
- b = 3*dystans/(ilość_kroków)^2;

przy założeniu, że ruch zaczyna się w chwili 0 i zaczyna w pozycji 0. Mając te współczynniki możemy odnajdywać kolejne położenia, podstawiając numer kroku do funkcji kwadratowej i dodając do wyniku offset, czyli pozycję początkową.

Przykładowa trajektoria ruchu w przestrzeni konfiguracyjnej:

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/przykladowa_trajektoria2.png)

Przykładowa trajektoria ruchu w przestrzeni operacyjnej:

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/trajketoria_uk%C5%82ad_wsp.png)


Analiza interpolacji ruchów przy użyciu rqt_plot:

- przestrzeń konfiguracyjna / interpolacja liniowa:

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/jint%20linear.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/jint%20linear%20states.png)

- przestrzeń konfiguracyjna / interpolacja wielomianowa:

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/jint%20polynomial.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/jint%20polynomial%20states.png)

- przestrzeń operacyjna / interpolacja liniowa (pozycja i orientacja*):

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/oint%20linear.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/oint%20linear%20position.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/oint%20linear%20orientation.png)

- przestrzeń operacyjna / interpolacja wielomianowa (pozycja i orientacja*):

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/oint%20polynomial.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/oint%20polynomial%20position.png)
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/lab_4/oint%20polynomial%20orientation.png)

* Warto zauważyć, że wykresy orientacji nie przypominają przebiegiem zarówno funkcji liniowej ani oczekiwanej funkcji wielomianowej. Dzieje się tak w związku z tym, że użytkownik oraz program przeliczają orientację układu współrzędnych za pomocą kątów RPY, jednak format wiadomości PoseStamped przyjmuje jako orientację kwaternion. Ponieważ przeliczanie RPY na kwaternion nie jest najprostszą funkcją matematyczną, przebiegi funkcji kwaternionu w czasie nie będą przypominać, niestety, liniowych bądź wielomianowych zmian kątów RPY.