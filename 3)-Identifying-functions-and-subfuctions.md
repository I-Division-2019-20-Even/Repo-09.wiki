## 2. Conceptual Design and Product Architecture
### 2.1 Establishing functions
|SI.No|Functions|
|------|----------|
|1.|Sense the ball|
|2.|Holding the ball|
|3.|Storing the ball|
|4.|Indicate when balls are empty|
|5.|Speed control|
|6.|Launching the ball|
|7.|Time gap between the ball launching|
|8.| Angle of launching|
|9.|Inclination of launching|
|10.|Portability|
|11.|Indicate machine ON and OFF| 
###  2.2 Function Tree 
|Ball storing and handling|Ball launching|Interface|Casing|
|-------------------------|--------------|---------|------|
|Sense the ball|Take ball|Machine On or off|  |
|Release the ball one at a time|launch the ball|Initiate launching|  |
|Store balls|Speed of the ball|Indicate whether balls are empty|  |
|           |Time gap between successive launching of the ball |Process completion| |
|           |Inclination|receive commands from the user|
|     | angle of launch |Notify user|One ball at a time|   |
|     | launching one ball at a time|  |  |
### 2.3Functional Clustering
Sub Systems Identified

1.Ball Storing and Handling Unit

2.Ball Launching Unit

3.Interface Unit

4.Casing 

### 2.4 Morphological chart
|Functions|means 1|means 2|means 3|means 4|
|---------|-------|-------|------|-----|
|Sense the ball|infrared sensor ![ir sensor](https://5.imimg.com/data5/PH/XF/MY-45321773/ir-sensor-module-for-arduino-2f-rasberry-pi-500x500.jpg)|proximity sensor ![ps](https://www.ato.com/content/images/thumbs/0000922_proximity-sensor-inductive-m18-3-wire-120v_550.jpeg) |ultrasonic sensor ![us](https://5.imimg.com/data5/BS/PN/MY-66278010/hc-sr04-ultrasonic-sensor-module-500x500.jpg)|photoelectric  sensor  ![photoelectric sensor](https://img1.exportersindia.com/product_images/bc-full/2019/7/5102663/photoelectric-sensor-1562131130-4981339.jpeg)|
|speed of the ball|cnc motor ![cnc](https://imgaz1.staticbg.com/thumb/large/oaupload/banggood/images/1C/44/9c1cff45-4732-4691-bc52-8ce0fa8a57a1.jpeg) |stepper motor ![stepper](https://5.imimg.com/data5/VP/FI/MY-19359249/stepper-motor-500x500.jpg)|servo   ![servo](https://www.jsumo.com/futaba-s3003-servo-motor-1961-73-B.jpg)|gear motor ![gear](https://imgaz1.staticbg.com/thumb/large/oaupload/banggood/images/0F/9F/5f2cb899-bf5e-4185-8148-94468a25af36.jpg)|
|indicators|led indication ![led](https://cpimg.tistatic.com/03155185/b/4/LED-Indicator-Lamps.jpg)|buzzer ![buzzer](https://www.picclickimg.com/00/s/MTYwMFgxNjAw/z/EvgAAOSw2x1XMBar/$/1Pcs-1-8S-RC-Lipo-Battery-Low-Voltage-Alarm-_1.jpg)|vibration indicator ![vb](https://i.ytimg.com/vi/aSK9auNiX-k/hqdefault.jpg) |proximity indicators ![pi](https://images-na.ssl-images-amazon.com/images/I/61be5v2tK5L._SX425_.jpg)|
|storing the ball|rectangular container ![rc](https://i5.walmartimages.com/asr/f99098cc-dd38-4529-ad14-80a61e23b014_2.912b21b2881799efc532d5566996c2df.jpeg?odnWidth=450&odnHeight=450&odnBg=ffffff)|circular container ![cc](https://butterflyimportexport.com.au/images/TAK08.jpg)|tray ![tc](https://assetscdn1.paytm.com/images/catalog/product/H/HO/HOMMULTIPURPOSETAHI1083221E74FDFE2/1563117248796_0..jpg?imwidth=320&impolicy=hq)|conical ![cc](https://images-na.ssl-images-amazon.com/images/I/311%2BvUcCu1L._SX342_.jpg) |







