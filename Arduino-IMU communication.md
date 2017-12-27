# Arduino-IMU communication

There should be only one master on a I2C bus at the same time (unless we use multimaster mode). Otherwise, one master may try to write to the I2C bus while the other master is using it, resulting in errors.

Since the **Raspberry Pi is already a master**, and I want to access the IMU **from the Arduino**, I must have two separate I2C buses that the Arduino connects to, one where it is a master(slave is IMU) and another where it is a slave(master is RasPi). When I put all three on the same port, it sometimes spewed errors when the RasPi tried to connect to Arduino when it was accessing the IMU.

So I had two choices:
* Set up virtual **master**, use normal I2C bus as **slave**
* vice versa

Since apparently it is [difficult to set up a software slave](https://forum.arduino.cc/index.php?topic=453892.0), I went with the former- with the [SoftI2CMaster Arduino Library](https://github.com/felias-fogg/SoftI2CMaster). I slightly changed the SparkFunLSM9DS1 library so it uses SoftWire.h.
