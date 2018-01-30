# Sound

`omxplayer 2.mp3 --vol 800`

## play from Python code
It started to get tiresome trying out various Python libraries only to find only support mp3, so I will just run a terminal command from python script.

uses the [subprocess](https://docs.python.org/3.6/library/subprocess.html) module
```python
import subprocess
from threading import Thread

def myThread(i):
  subprocess.run(["omxplayer", str(i)+".mp3", "--vol", "800"], timeout=4)
def playSound(i):
  t=Thread(target=myThread, args=(i,))
  t.start()

```

It doesn't work reliably... will convert to WAV  
https://support.apple.com/en-us/HT204310

Use pygame to play it, but I can't install pygame...
[Install pygame in Ubuntu Mate](https://forum.pine64.org/showthread.php?tid=5061), [Unable to run “sdl-config”](https://raspberrypi.stackexchange.com/questions/66418/unable-to-run-sdl-config)
```
sudo -H pip install --upgrade pip
sudo -H pip3 install pygame
```

-> use omxplayer after all. Send a Int32 message to ros topic "audio" to play that WAV file. Like:
```python
import rospy
from std_msgs.msg import Int32
pub=rospy.Publisher('audio', Int32, queue_size=10)
rospy.init_node('talker', anonymous=True)
pub.publish(2)
```
## R2D2 sounds
located in catkin_ws/src/mmm_control/audio
* 1 scream
* 2 cute beep
* 6 startup
* 7 cute beep
* 9 comment
* 10 zoom
* 13 complain
* 16 whistle
* 17 roger
* 21 drop dead
* 22 assortment
