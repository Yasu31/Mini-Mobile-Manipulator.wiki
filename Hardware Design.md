# Hardware design
better put in one feature that stands out

# files in this Wiki
* [KXR robot arm assembly manual](Kondo_Robot_arm/KXR-A5_AssyManual_V_1_0.pdf)
* [parts list](Kondo_Robot_arm/parts.pdf)

# specs
## KXR robot arm
6 ~ 7.4 V
### powering options
6.6 V, 1450 mAh [Li-fe battery](http://kondo-robot.com/product/life_f2_1450)
7.2 V, 800 mAh [Ni-MH batttery](http://kondo-robot.com/product/02335)
6 V, 2 A [AC adapter](http://kondo-robot.com/product/03141)

## Raspberry pi
5V

2.5 A (Recommended PSU current capacity), 1.2 A(Maximum total USB peripheral current draw), 400 mA(Typical bare-board active current consumption)

1.34 A max for a Pi3 model B with HDMI display attached

connect to micro USB (or [GPIO pin](https://www.modmypi.com/blog/how-do-i-power-my-raspberry-pi)?)
based on [this page](https://www.raspberrypi.org/help/faqs/#power)

[RasPi 3 model B circuit](https://www.raspberrypi.org/documentation/hardware/raspberrypi/schematics/Raspberry-Pi-3B-V1.2-Schematics.pdf)
### powering options
* [SI-8050S](http://akizukidenshi.com/catalog/g/gK-06733/) switching regulator : used [here](https://b.eax.jp/eh/4250/)
* [Recom Switching Regulator, 6.5 → 18V Input, 5V Output, 1A](https://uk.rs-online.com/web/p/dc-dc-converters/6727124/?searchTerm=672-7124&relevancy-data=636F3D3126696E3D4931384E525353746F636B4E756D6265724D504E266C753D656E266D6D3D6D61746368616C6C26706D3D5E5C647B337D5B5C732D2F255C2E5D5C647B332C347D2426706F3D313426736E3D592673743D52535F53544F434B5F4E554D424552267573743D3637322D373132342677633D4E4F4E4526) : used [here](https://ianrenton.com/hardware/raspberry-tank/tank-day-9-power-to-the-pi/)



[Data sheet](http://www.semicon.sanken-ele.co.jp/sk_content/si-8050s_ds_jp.pdf),  [Application note](http://www.semicon.sanken-ele.co.jp/sk_content/si-80xxsseries_an_jp.pdf)

cf. schematics for [RaPiRo](http://doc.switch-science.com/rapiro/documents/servo-motor-controller-board.pdf) uses LD29150DT50R

cf. [SPACE LABORATORY西東京　ロボット研究所その１](http://www.hi-ho.ne.jp/spacelab/archives/3847/) [その２](http://www.hi-ho.ne.jp/spacelab/archives/tag/回路図/)

*  
# CAD data
## Kondo Kagaku servos
made by [Kondo Kagaku](http://kondo-robot.com/)

[Servo CAD data](http://kondo-robot.com/archives/14972)

## Raspberry pi
[CAD data](https://www.raspberrypi.org/documentation/hardware/raspberrypi/mechanical/README.md)
