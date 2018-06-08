This page is about how to build a mini button pusher, which works in a very limited space, for a device. In our case, we take the [`IQ recorder`](https://www.rohde-schwarz.com/us/product/iqr-productstartpage_63493-11213.html) as an example to share the design idea of the pusher.

Design goals
- little but powerful mechanical structure to push the button
- able to remote control via network

## Mechanism
The motion of pushing a button is linear. However, thinking of a driver naturally is a motor or step motor, which provides the drived components the power of circular motion. The first difficult issue is how to **change the circular motion to the linear motion**. <br/>
The next is how to **get the structure as small as possible** to fit in the space between the front panel of the IQ recorder and its handle.

The simple and primitive mechanism is always appreciated to solve the hard puzzle. We choose the cam, as the following showed, which is a powerful and intuitive mechanism to realize the motion of unwrapping the curve to the straight. Also, it needs a very little space to complete the task. <br/>
![cam](https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/cam.gif)

In our test for the motion, we found that a full turn of the circle is too long for pushing. A comparatively short to-and-fro motion is enough. The the step motor is necessary.

## Circuit
After selecting the mechanism, next is to connect the driver, a step motor in this case, to its control board. We choose the `raspberry pi` for remote control, a `ULN2003` board for motor driver control, a power supply (12V/1.5A) to provide enough electric power. 

<div>
<img src="https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/buttonPusher_bb.png" alt="bb" height="240"  width="320" style="vertical-align:middle;">
&nbsp;&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/buttonPusher_schem.png" alt="schem" height="240" width="320" style="vertical-align:middle;">
</div>

Using the circuit and the code lanuched in `raspberry pi` to set up the [`GPIO`](https://www.raspberrypi.org/documentation/usage/gpio/) pins, the motor or the step motor can start to work as the command set in code. 

## Communication between `raspberry pi` and remote server
If we want to control the motor via the network to `raspberry pi`, you may think of using `ssh--command`. It sincerely is a good choice. But nobody wants to login in and out every time. <br/>
To do it in a simple way, we set up a server in `raspberry pi` to listen the command from a special port 5025, which is the same as the DAQ devices from R&S company to receive the remote commands, and a client in remote server to send the command to `raspberry pi`. It can be easily achieved using `socket` in Python3.

One important point is to get the server, our code `buttonPusher_Slave.py`, running all the time when the `raspberry pi` is on. <br/>
Adding the line above `exit 0` to the `/etc/rc.local` can execute the script at boot.
```
python3 /path/to/file/buttonPusher_Slave.py &
```

## Control Mode
The main use for the button pusher is to shutdown or boot the IQ recorder, which always needs 0.5 seconds staying for pressing. If the IQ recorder suddenly comes to a screeching halt, a OS freezing or even be accessed by other server, the pusher will need 6 seconds to let the power off. For our case, it is typical to have a eye on the status of IQ recorder, which results a remote login.

In summary, we choose waiting for 0.5 seconds for power on and waiting for 6 seconds for power down.

Normal mode
- Turn on: to boot the IQ recorder (the rod moves forward to press the button, waits for 0.5 seconds and then moves back to the starting point)
- Turn off: to shutdown the IQ recorder (the rod moves forward to press the button, waits for 6 seconds and then moves back to the starting point)

Debug mode
- step movement controller: to calibrate the rod's starting point (the rod moves with the input steps in the selected direction) <br/>
p.s. in this mode the normal modes are disabled<br/>
&nbsp;&nbsp;&nbsp;
using `ctrl-h` to hide or show this mode

<div>
<img src="https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/NormalMode.png" alt="normalMode" height="240"  width="320" style="vertical-align:middle;">
&nbsp;&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/HiddenMode.png" alt="debugMode" height="240" width="320" style="vertical-align:middle;">
</div>

## All Finished!

<div>
<img src="https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/buttonPusher.gif" alt="camStep" height="320" width="200" style="vertical-align:middle;">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/SchottkySpectroscopyIMP/remote-buttonpusher/master/wiki-pic/buttonPusher_cam.JPG" alt="buttonPusher" height="320" width="440" style="vertical-align:middle;">
</div>