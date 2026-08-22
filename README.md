# EuroFly
**EuroFly** is a 5 inch freestyle FPV drone based on Basher 5 carbon frame featuring high durability and high customization from aspect to functionality. The Frame is made by T300 2.5mm carbon while the Arms are made from T700 6mm carbon for high durability. The custom made **Flight Controller** features a high speed dual core **STM32H743**, 4 JST connectors for essential modules and pads on the bottom side exposing many interfaces as I2C, SPI and UART but also GPIO pins for high versality.

While EuroFly drone will use DJI O4 wide air unit for camera and video transmitter it also supports analog video including an OSD for a better experience.

### Why I've build it?
I chose to build this FPV in order to make it very customizable and open source so anyone could build it and even contribute to make it better for the community. When starting to design the drone I was frustrated with the limited information about the frame the required parts to build the drone. So for a better understanding I've modeled it in CAD and also made a short video that shows all the parts of the drone. I had many ideas like having a lidar sensor for altitude and side sensors for object avoidance so I've made the FC versatile to support all my future ideas(or somebody else's ideas)

## More technical details
The drones uses 4x 2306 motor at 1700KV, the specific model is called [XING-E Pro 2306 FPV](https://iflight-rc.eu/ro-ro/products/xing-e-pro-2306-fpv-motor?variant=44312743084297) but any 2207 and 2306 fits. For this build I chose 5.1 inch at 3.5 pitch propellers for balance between speed, maneuverability and fly time.

Motors are protected by a motor cover that should be 3d printed with ASA or other materials that are recommended for outside use.

I chose a 2400mAh battery with a 150C rating as it is the maximum size that can be used on the drone without risking a battery strike by the props as battery might slightly move while flying.

Recommended ESC is anything that can handle over 45A per channel and a screw size of 30.5x30.5mm although you can also use a 20x20mm ESC as the Basher 5 frame supports that.

Any transmitter based on the ExpressLRS will work on the drone as they required only a UART interface for communication.  

### More about Flight Controller:
  * STM3243VIH6 BGA package, featuring 2MB of flash and 1MB RAM
  * 8mMHz crystal clock
  * BMP585 barometer with centimeter resolution
  * Support for both ICM42688-P and BMI270 (ICM42688 is often out of stock so BMI270 was chosen to replace that when out of stock)
  * 4 JST connectors
  * 7 UART ports(in total)
  * 1 SPI
  * 1 I2C
  * 3.3V, 5V and 9V BEC
  * 16MB black box
  * AT7456E OSD
  * Serial Debug
  * Debug LEDs for power paths and MCU.





    

