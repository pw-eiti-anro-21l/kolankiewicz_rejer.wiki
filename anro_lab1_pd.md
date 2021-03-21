Po pobraniu paczki należy dać source paczki ". install/setup.py", po czym uruchomić program za pomocą komendy "ros2 launch anro_lab1_pd custom_teleop_launch.py"

custom_teleop.py - node publikujący na temacie "/turtle1/cmd_vel" odpowiednie wiadomości typu Twist(), zależne od wciśniętych klawiszy;
custom_teleop_launch.py - plik roslaunch, który uruchamia jednocześnie node turtlesim_node oraz paczkę "anro_lab1_pd";


![](https://github.com/pw-eiti-anro-21l/kolankiewicz_rejer/blob/8d48beeb1ba090e511c4ee58f24aae3a98726053/Screenshot%20from%202021-03-21%2020-04-04.png)