Aby uruchomić program, należy pobrać paczkę "anro_lab3_pd" do swojego środowiska roboczego, po czym zbudować ją za pomocą komendy "colcon build --symlink-install --packages-select anro_lab3_pd". Po każdej zmianie zachodzącej w plikach należy zbudować paczkę od nowa tą samą komendą.

W celu uruchomienia symulacji w RVIZie należy w środowisku roboczym wprowadzić komendę ". install/setup.bash" w każdym włączonym terminalu. Paczkę z wizualizatorem RVIZ uruchamiamy przez "ros2 launch anro_lab3_pd movable.xacro.launch.py", a paczkę sterującą w osobnym terminalu przez "ros2 launch anro_lab3_pd joint_state_publisher.launch.py".

Uwaga1: W plikach "NONKDL_DKIN.py" i "KDL_DKIN.py" znajduje się odniesienie do pliku znajdującego się w paczce "dh_matrix.txt". Może zdarzyć się, że program nie będzie wyświetlał części symulacji, ponieważ nie zczytuje właściwego pliku. W takiej sytuacji należy w obu tych plikach wprowadzić w odpowiednim miejscu ścieżkę bezwzględną do pliku w swoim komputerze.


