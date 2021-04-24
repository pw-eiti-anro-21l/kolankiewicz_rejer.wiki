Aby uruchomić programy, należy pobrać paczkę do swojej przestrzeni roboczej i zbudować paczkę za pomocą komendy 
"colcon build --symlink-install --packages-select anro_lab2_pd".

W celu ustawienia długości członów manipulatora należy w pliku "dh_matrix.txt" wprowadzić parametry DH według kolejności w pierwszej linijce i uruchomić program "dh_converter.py". Program ten konwertuje przekazane parametry DH na odpowiednie translacje i rotacje kolejnych członów i stawów. Wartości te zapisuje w pliku "param.yaml", skąd te wartości są pobierane do plików xacro. W przypadku problemów z modyfikacją parametrów należy upewnić się, że ścieżki plików w konwerterze są wpisane poprawnie.

*Uwaga: po każdej zmianie długości członów należy zbudować paczkę komendą wyżej - każde zbudowanie nadpisuje nowe parametry do plików.

1) Wersja statyczna:
Należy w nowym terminalu wejść do przestrzeni roboczej, w której zbudowało się paczkę i uruchomić plik launch komendą
"ros2 launch anro_lab2_pd static.xacro.launch.py". W wizualizatorze RVIZ wyświetli się trójkolorowy manipulator o zadanych długościach.

2) Wersja ruchoma:
Należy w nowym terminalu wejść do przestrzeni roboczej, w której zbudowało się paczkę i uruchomić plik launch komendą
"ros2 launch anro_lab2_pd movable.xacro.launch.py". Wizualizator RVIZ wyświetli manipulator, którego wszystkie człony będą wychodzić z punktu (0, 0, 0) i będą białe. W osobynm terminalu, w tej samej lokalizacji należy uruchomić plik sterujący komendą "ros2 launch anro_lab2_pd joint_state_publisher.launch.py". W wizualizatorze manipulator powinien ustawić się we właściwej pozycji, co będzie widoczne za sprawą kolorów, które pojawią się na członach. Pojawi się również osobne okienko z trzema suwakami, które pozwalają odpowiednio sterować manipulatorem:
- pierwszy suwak porusza podstawą w górę i w dół na długość członu,
- drugi suwak obraca ramieniem robota,
- trzeci suwak obraca narzędziem.
3) Graf przedstawiający zależności węzłów i tematów:

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/rosgraph.png)

4) Wizualizacja robota w programie rviz:

.
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/Screenshot%20from%202021-04-11%2021-03-32.png)

5) Wykres przedstawiający pełen zakres ruchu przegubów. Przegub typu prismatic - joint_states/position[0]- porusza się w zakresie od 0 do -1. Dwóm przegubom typu continous odpowiadają pozostałe przebiegi - zakres od -pi do pi.

![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/rqt_plot_lab2.png)
