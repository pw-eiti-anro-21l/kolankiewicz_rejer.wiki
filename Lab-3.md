Aby uruchomić program, należy pobrać paczkę "anro_lab3_pd" do swojego środowiska roboczego, po czym zbudować ją za pomocą komendy "colcon build --symlink-install --packages-select anro_lab3_pd". Po każdej zmianie zachodzącej w plikach należy zbudować paczkę od nowa tą samą komendą.

W celu uruchomienia symulacji w RVIZie należy w środowisku roboczym wprowadzić komendę ". install/setup.bash" w każdym włączonym terminalu. Paczkę z wizualizatorem RVIZ uruchamiamy przez "ros2 launch anro_lab3_pd movable.xacro.launch.py", a paczkę sterującą w osobnym terminalu przez "ros2 launch anro_lab3_pd joint_state_publisher.launch.py".

Oba węzły odczytują parametry DH bezpośrednio z pliku "dh_matrix.txt". Od tego momentu zależnie od węzła wykorzystywane są inne narzędzia, by te parametry i informacje z tematu JointState przekształcić na pozycję końcówki:

1. NONKDL_DKIN: z każdego wiersza macierzy DH tworzona jest macierz translacji za pomocą biblioteki mathutils. Macierze te są liczone w każdej iteracji kodu z poprawką na odczytane z tematu "JointState" wartości przesunięcia / obrotu stawów manipulatora. Na koniec obliczamy iloczyn wszystkich macierzy translacji, po czym z tej macierzy za pomocą metod "to_quaternion()" i "to_translation()" pobieramy informacje o położeniu i orientacji końcowego układu współrzędnych, które to publikujemy na temacie "PoseStamped/nonkdl_pose".

2. KDL_DKIN: biblioteka PyKDL pozwala użyć bezpośredniej metody "Frame.DH(a, alfa, d, theta)" by uzyskać macierze rotacji i translacji z każdego wiersza parametrów DH. Tworzymy łańcuch jointów i ramek (obiekty charakterystyczne dla biblioteki PyKDL: joint określa typ zmiany układu, np. przesuwny, obrotowy, frame określa położenie i rotację obiektu względem zera poprzedniej ramki, chain określa zbiór segmentów układu (joint+frame)), gdzie w naszym przypadku ramki to kolejne macierze obliczone metodą Frame.DH(), a jointy są określone dla naszego manipulatora bezpośrednio z modelu. Później tworzymy krotkę wartości na jointach pobierane z "JointStates". Tą krotkę wartości wraz z łańcuchem reprezentującym nasz manipulator wrzucamy do solvera ChainFkSolverPos_recursive, który zwraca ramkę końcową względem pierwszej, czyli określa bezpośrednio położenie końcówki względem bazy układu. Pobieramy z tej ramki odpowiednie informacje w postaci kwaternionu i wektora translacji i dane te publikujemy na "PoseStamped/kdl_pose".

Graf zależności węzłów i tematów:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/rosgraph_lab3.png)

W wizualizatorze RVIZ w liście opcji wyświetlania po lewej stronie można podświetlić lub schować odpowiednie części wizualizacji:
 - RobotModel pokazuje części manipulatora w postaci połączonych boxów;
 - TF pokazuje układy współrzędnych kolejnych jointów manipulatora połączonych cienkimi strzałkami;
 - Pose pokazuje się dwa razy, raz na temacie "nonkdl_pose", raz na temacie "kdl_pose", odpowiednie Pose pokazują położenie końcówki obliczone za pomocą węzłów NONKDL i KDL w postaci trójki strzałek wskazujących zorientowanie końcówki, a których wspólny początek określa położenie względem zera RVIZa.

Odpowiednie elementy można włączać i wyłączać, aby pozostałe były lepiej widoczne. Gdy wszystkie układy są włączone na ekranie widać manipulator, z którego końcówki wychodzą narzędzie oraz dwa powiększone układy współrzędnych z NONKDL i KDL.
Wizualizacja robota oraz pozycji uzyskanej za pomocą węzła kdl i nonkdl:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/Screenshot%20from%202021-04-26%2000-19-25.png)
Wizualizacja z wyłączonym kdl:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/Screenshot%20from%202021-04-26%2000-19-29.png)
Wizualizacja samego robota:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/Screenshot%20from%202021-04-26%2000-19-33.png)

Wykresy z rqt_plot na tle analogicznych sterowań na temacie /joint_states (za każdym razem sterowanie pierwszego suwaka zmieniało się z 0 na -1, drugiego i trzeciego z 0 na pi):


Temat kdl_pose/pose/position:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/kdl_position.png)
Temat kdl_pose/pose/orientation:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/kdl_orientation.png)
Temat nonkdl_pose/pose/position:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/nonkdl_position.png)
Temat nonkdl_pose/pose/orientation:
![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/main/screens/kdl_orientation.png)

Porównując parami przebiegi pozycji i orientacji dla tematów /nonkdl_pose i /kdl_pose można zauważyć, że odpowiedzi układów są takie same z dokładnością do jakości sterowania ręcznego, co oznacza, że oba węzły KDL i NONKDL zwracają ten sam wynik.


