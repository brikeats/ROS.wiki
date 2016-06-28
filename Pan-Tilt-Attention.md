The `maestro_driver` node provides low-level access to the servos. When the driver is initialized, you must specify which servos (identified by serial number) are plugged into which pins. It produces an action server which listens for `set_angle` messages. These messages will set the target angle (relative to center) for a specific servo. The driver also has services to set the servos' max speed (deg/s) and max acceleration (deg/s^2). These tell the maestro controller to use hardware control to restrict the change of the target angle. 

When the pan-tilt node is initialized, you must specify the pan servo pin number, and the tilt servo pin number. 

The pan-tilt should accept messages to set the servo speed/acceleration. They can be specified manually (as a set of 4 floating point values), but there should be a number of preset speed/acceleration settings saved as yaml files in a calibration directory (`~/.ros`). These settings should be given descriptive names -- `twitchy.yaml`, `attentive.yaml`, `sleepy.yaml`, etc -- so that you can set the "mood" by name.

In order to tell it where to look, it will accept either an interruptable hard target for pan/tilt, or an acceleration in a particular direction.

Eventually, I will need to come up with a way to decide, given a time series of detected objects (x, y, class, maybe z), how hard to torque. ...or could make this a reinforcement learning problem.





