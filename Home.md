Several of the devices require sudo access. You can run sudo commands without being prompted for the password by `sudo visudo -f /etc/sudoers.d/90-cloudimg-ubuntu` and adding a line like `<your username> ALL=(ALL) NOPASSWD:ALL` to the end.

-----

A good marker system is [here](http://wiki.ros.org/ar_track_alvar). I'll be using these markers as a crutch while working on mapping and navigation-related stuff.
