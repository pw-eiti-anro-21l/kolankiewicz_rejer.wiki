Po pobraniu paczki należy dać source paczki ". install/setup.py", po czym uruchomić program za pomocą komendy "ros2 launch anro_lab1_pd custom_teleop_launch.py"

custom_teleop.py - node publikujący na temacie "/turtle1/cmd_vel" odpowiednie wiadomości typu Twist(), zależne od wciśniętych klawiszy;
custom_teleop_launch.py - plik roslaunch, który uruchamia jednocześnie node turtlesim_node oraz paczkę "anro_lab1_pd";
![](https://www.google.com/search?q=grafika&newwindow=1&client=ubuntu&hs=SBm&channel=fs&sxsrf=ALeKk00wF8Q3pNbqikN3e_KSNsgqxfZi9g:1616352950345&tbm=isch&source=iu&ictx=1&fir=1vz2eKmYj5gHhM%252CcpymlB-namGgzM%252C_&vet=1&usg=AI4_-kRO0hh8cOi9fZSrj1caGtnQF_CMmA&sa=X&ved=2ahUKEwjt8777h8LvAhXNtYsKHfu9CNwQ9QF6BAgCEAE&biw=1848&bih=979#imgrc=1vz2eKmYj5gHhM)