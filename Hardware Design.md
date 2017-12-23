# Hardware design
better put in one feature that stands out

# files in this Wiki
* [KXR robot arm assembly manual](Kondo_Robot_arm/KXR-A5_AssyManual_V_1_0.pdf)
* [parts list](Kondo_Robot_arm/parts.pdf)

# Manufacturing
was going to use a 3D printer, but laser-cutting may be better?

[Video-How I design a laser cut box in Fusion360](https://www.youtube.com/watch?time_continue=301&v=vT_FH3lL-3A)
# specs & notes
## battery
* 6.6 V, 1450 mAh [Li-fe battery](http://kondo-robot.com/product/life_f2_1450)
* 7.2 V, 800 mAh [Ni-MH batttery](http://kondo-robot.com/product/02335)(Nickel-metal hydride battery, ニッケル水素電池)
* 6 V, 2 A [AC adapter](http://kondo-robot.com/product/03141)
* find something [from here](http://www.sengoku.co.jp/mod/sgk_cart/search.php?cid=3829), like [this Li-Po](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-53KP#)?
Do a lot of research if I'm using a battery!

-> will probably use Kondo's 7.2V battery
## KXR robot arm
6 ~ 7.4 V, probably ~2A
### powering options
direct from battery

## Raspberry pi
5V

2.5 A (Recommended PSU current capacity), 1.2 A(Maximum total USB peripheral current draw), 400 mA(Typical bare-board active current consumption)

1.34 A max for a Pi3 model B with HDMI display attached

connect to micro USB (or [GPIO pin](https://www.modmypi.com/blog/how-do-i-power-my-raspberry-pi)?)
based on [this page](https://www.raspberrypi.org/help/faqs/#power)

[RasPi 3 model B circuit](https://www.raspberrypi.org/documentation/hardware/raspberrypi/schematics/Raspberry-Pi-3B-V1.2-Schematics.pdf)
### powering options
* [SI-8050S](http://akizukidenshi.com/catalog/g/gK-06733/) switching regulator : used [here](https://b.eax.jp/eh/4250/) [Data sheet](http://www.semicon.sanken-ele.co.jp/sk_content/si-8050s_ds_jp.pdf),  [Application note](http://www.semicon.sanken-ele.co.jp/sk_content/si-80xxsseries_an_jp.pdf)
* [Recom Switching Regulator, 6.5 → 18V Input, 5V Output, 1A](https://uk.rs-online.com/web/p/dc-dc-converters/6727124/?searchTerm=672-7124&relevancy-data=636F3D3126696E3D4931384E525353746F636B4E756D6265724D504E266C753D656E266D6D3D6D61746368616C6C26706D3D5E5C647B337D5B5C732D2F255C2E5D5C647B332C347D2426706F3D313426736E3D592673743D52535F53544F434B5F4E554D424552267573743D3637322D373132342677633D4E4F4E4526) : used [here](https://ianrenton.com/hardware/raspberry-tank/tank-day-9-power-to-the-pi/)
* [V7805-1000](http://akizukidenshi.com/catalog/g/gM-06350/) : used for RasPi

cf. schematics for [RaPiRo](http://doc.switch-science.com/rapiro/documents/servo-motor-controller-board.pdf) uses LD29150DT50R

cf. [SPACE LABORATORY西東京　ロボット研究所その１](http://www.hi-ho.ne.jp/spacelab/archives/3847/) [その２](http://www.hi-ho.ne.jp/spacelab/archives/tag/回路図/)

## Arduino nano
I use a [clone device](http://www.aitendo.com/product/10700) with CH340G USB-Serial conversion chip -> drivers need to be installed

* [pySerial library](http://pyserial.readthedocs.io/en/latest/pyserial.html)

cf. [Vendor website (Chinese)](http://www.wch.cn/download/CH341SER_LINUX_ZIP.html)

cf. [CH340 for Linux, on GitHub](https://github.com/lizard43/CH340G)
### powering options
directly connect USB to Raspberry Pi, thus using 5V. Amp draw should be negligible.
# electronic components
## [SI-8050S](http://akizukidenshi.com/catalog/g/gK-06733/)
Components I'll use:
* Heat sink: put in screw before soldering
* [150μF capacitor](http://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-4J4L)
* 1000μF capacitor
* Schottky barrier diode [1N5822](http://akizukidenshi.com/catalog/g/gI-02229/)
## エッチング用基盤 100mm x 150mm
ロッカーに置いてあります
## 9DOF motion sensor [LSM9DS1](https://www.switch-science.com/catalog/2734/)
so cheap compared to the others! Operates at 3.3V

[Raspberry Pi library for this](https://github.com/akimach/LSM9DS1_RaspberryPi_Library)

[Arduino Library](https://github.com/sparkfun/LSM9DS1_Breakout)
# CAD data
## Autodesk Fusion 360 for modeling
free for students!

[Basic tutorial here](https://knowledge.autodesk.com/search-result/caas/CloudHelp/cloudhelp/ENU/Fusion-GetStarted/files/GUID-CC9A8E39-356C-43EA-9EDD-0E9C1321E0F2-htm.html)
## Kondo Kagaku servos
made by [Kondo Kagaku](http://kondo-robot.com/)

[Servo CAD data](http://kondo-robot.com/archives/14972)

## Raspberry pi
[CAD data](https://grabcad.com/library/raspberry-pi-3-1)

## Arduino nano
[CAD](https://grabcad.com/library/arduino-nano-v3-1)
