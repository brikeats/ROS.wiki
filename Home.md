Controlling the GPIOs on the pi requires sudo access.  In fact, using wiringpi without sudo causes the shell to freeze. Following [these instructions],(https://www.cyberciti.biz/faq/linux-unix-running-sudo-command-without-a-password/), I let user `brian` run anything as root without password. `sudo visudo` and append the line `brian ALL=(ALL) NOPASSWD:ALL`. Then, in the launch file, specify the "launch-prefix" like so, `<node pkg="my_pkg" type="my_node" name="my_super_node" launch-prefix="sudo"/>`. 

-----

A good marker system is [here](http://wiki.ros.org/ar_track_alvar). I'll be using these markers as beacons while working on mapping and navigation-related stuff.
