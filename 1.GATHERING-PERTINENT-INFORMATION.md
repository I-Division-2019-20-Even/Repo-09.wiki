
# NEED STATEMENT

Ball launcher 
Decathon Hubli is introducing a new gaming arena for novice players.
It needs an automatic ball launching machines for various ball games. 

## INTRODUCTION
A ball launching machine is a device which launches ball for a given distance with the use of mechanical parts like motors 
, Servo Support, wheels,PVC Base,Bolts,Arduino and motor controller,Ping Pong Balls!
innovators have been building ball launchers to make it more efficient in an attempt to replace human throwers in table tennis tournaments.In order to build such a device one must obtain skills and knowledge about the mechanism involve in building such a device including knowlwdge about computer science engineering,electrical engineering,mechanical and machining.
## 1.1.What kind of information sources are to be searched?
   
[ping pong launcher](https://youtu.be/aiz_cN2QWQ8)
![ping pong ball](https://miro.medium.com/max/2912/1*7iM7OfskA9OZEI2B5xW4_g.png)

This a ping pong ball launcher with a 3D printer and the base with a CNC or laser-cutting machine. The balls are propelled by two counter-rotating wheels, and the angle of launch is controlled via servos.
![ping pong ball launcher](https://cdn.instructables.com/FZD/LJON/H6MF42AQ/FZDLJONH6MF42AQ.LARGE.jpg?auto=webp&width=1024&height=1024&fit=bounds)

## 1.2 what are the existing solutions to the problem?
these are the existing solutions to the problem
![ball launcher image](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwj_1_qO_5bnAhVzzzgGHelrAFIQjRx6BAgBEAQ&url=https%3A%2F%2Fforum.arduino.cc%2Findex.php%3Ftopic%3D373715.0&psig=AOvVaw0JPnCZXlFgcYfwyjvZslwK&ust=1579761829900659)
     Design

The whole robot was controlled by a PIC32 microcontroller, the code was in C and was compiled on the PIC using a PICkit 3, and it was developed in MPLab X. The features and peripherals that we used to complete the task include interrupts, change notifications, clocking, control of brushed DC, stepper, and servo motors, and sensing with push buttons, IR sensors, and encoders.

Base
We laser cut a base from acrylic and attached two omnidirectional wheels and a caster to it. The wheels were actuated by stepper motors which were controlled from the PIC through Pololu motor drivers. The base was designed with a 90 degree angle in the front so that if the robot ran into a wall the omnidirectional wheels would allow it to slide into the corner to line up with the goals.

Sensing
Two push buttons on the front edges of the base sensed with the robot was driving into the wall or corner, and these buttons triggered change notification interrupts in the PIC. The goals and the ping pong ball dispenser in the arena were designated by emitting IR light at specified frequencies. I helped my team develop a sensor with and IR photodiode and a filter to distinguish between the goal and dispenser lights.

Actuating
The dispenser was triggered by breaking a vertical laser beam. We placed a stick on the spindle of a servo motor and rotated the motor back and forth six times to fill the hopper with balls. The servo motor was controlled by sending the appropriate duty cycle of a square wave signal using the pulse width modulation feature of the PIC. The ping pong ball shooter was a small DC motor that turned on to shoot the balls when the robot was in place.

Electronics
As we introduced new subsystems into the project, our prototyping breadboards became increasingly complex, messy, and buggy. I took it upon myself to convert individual electrical subsystems to printed circuit boards once they were tested and ready for the change. I made all the designs in the PCB design freeware Eagle and printed all the boards on one-sided copper film boards from a mill.


## 3.Have u gone through any diy projects?
The reffered websites are as follows.
1.[instructables.com](https://www.instructables.com/id/Arduino-controlled-Ping-Pong-Balls-Launcher/)
2.[mechatronics](https://drewbwarren.github.io/drewbwarren.github.io/projects/2015/12/09/ping-pong-shooter/)
3.[engineer garage](https://www.engineersgarage.com/electronics/)
4.[ping pong ball using ardino](https://youtu.be/RFDM0WiaJtw)
5.[ping pong ](https://youtu.be/GhKSC-06HOg)
6.https://youtu.be/_nD-xgk0bto
7.[ping pong ball launcher](https://learn.adafruit.com/ping-pong-ball-launcher-with-cpx)

![ball launcher](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjF3Pb2hZfnAhWbyDgGHRiKDvAQjRx6BAgBEAQ&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DGhKSC-06HOg&psig=AOvVaw0JPnCZXlFgcYfwyjvZslwK&ust=1579761829900659)


# 4.What all components &sub-components do you feel are needed for your project?List out each component with details you have found out 
|SI.no|Components/parts used|Mechanism/principal identified|Links|
|-----|--------------------------|---------------------------------|-----|
|1|Arduino mega|Arduino is an open source microcontroller which can be programmed|www.forum.arduino.cc|
|2|DC motor|electrical machine which converts electrical energy into mechanical energy Chassis|www.electronics-tutorials.com|
|3|Servo motor|A servo motor is a actuator that allows for precise control of angular or linear position,velocity and acceleration|www.freetronics.com|
|4|Stepper motors|Motors with a special arrangement of coils that allow you to turn a fraction of a deegre by sending a pulses to the motor|www.freetronics.com|
|5|Stepper motor driver ULN2003|to drive high current loads using digital logic circuits like arduino|www.theengineeringprojects.com|
|6|Circuit Board|Base plate insulating material separated from the conductive copper foil surface layer|www.techopedia.com|

# 5.Make sure that the information you collect are recent enough
As per the lit.survey the information collected are of the year 2018-2019

# 6.What direct solutions are available for the need statement given for you?List all those solutions with images and brief description with proper citation.
I will divide the necessary parts in two groups: the ones that are 3D printed or cut and the othrs you have to buy.

Fabricated parts:

    * Main Body
    *Servo Support
    *Two wheels
    *Two motor supports
    *PVC Base
Other parts:
    *Servo
    *Two motors
    *Two o-rings 
    *Bolts
    *Arduino and motor controller
    *Ping Pong Balls!
 ##  Step 1: Gather the Pieces
![1](https://cdn.instructables.com/FIR/Z884/H5TU9MD0/FIRZ884H5TU9MD0.LARGE.jpg?auto=webp&frame=1&fit=bounds)
 ##  Step 2: Mount the Servo Support
![2](https://cdn.instructables.com/F3W/KFGX/H5TU9MD8/F3WKFGXH5TU9MD8.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)
![](https://cdn.instructables.com/F6U/RYUM/H5TU9MD9/F6URYUMH5TU9MD9.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)

Just use the two bolts to attach it to the main body.

## Step 3: Add the Servo
![3](https://cdn.instructables.com/FGX/HYR0/H5TU9MDH/FGXHYR0H5TU9MDH.LARGE.jpg?auto=webp&frame=1&fit=bounds)
![4](https://cdn.instructables.com/FFB/PP8G/H5TU9ME2/FFBPP8GH5TU9ME2.LARGE.jpg?auto=webp&frame=1&width=300&fit=bounds)
![5](https://cdn.instructables.com/FRG/3L8V/H5TU9MDI/FRG3L8VH5TU9MDI.LARGE.jpg?auto=webp&frame=1&width=300&fit=bounds)
![6](https://cdn.instructables.com/FNR/0MJH/H5TU9MDJ/FNR0MJHH5TU9MDJ.LARGE.jpg?auto=webp&frame=1&width=300&fit=bounds)

Attach the servo to the support using two screws. If you want, a zip tie will reinforce it.

To dispense the balls correctly you may need to cut your servo horn as you can see on the picture.

## Step 4: Attach the Motor Supports to the Base
![7](https://cdn.instructables.com/F8R/IWG5/H5TU9MDV/F8RIWG5H5TU9MDV.LARGE.jpg?auto=webp&frame=1&fit=bounds)
![](https://cdn.instructables.com/F4P/OW4Z/H6MF3Y49/F4POW4ZH6MF3Y49.LARGE.jpg?auto=webp&frame=1&width=263&height=1024&fit=bounds)
![8](https://cdn.instructables.com/FRU/MYSL/H6MF3Y48/FRUMYSLH6MF3Y48.LARGE.jpg?auto=webp&frame=1&width=263&height=1024&fit=bounds)

Just screw them to the base and insert the motors on their place.

## Step 5: Mount the Wheels
![9](https://cdn.instructables.com/FKN/8GWE/H5TU9MEG/FKN8GWEH5TU9MEG.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)
![10](https://cdn.instructables.com/FF4/YNZE/H5TU9MEI/FF4YNZEH5TU9MEI.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)

Simply place the o-rings on the two wheels.

## Step 6: Mount the Main Body on the Base and Attach the Wheels to the Motors
![11](https://cdn.instructables.com/FX2/UF0Z/H5TU9MEQ/FX2UF0ZH5TU9MEQ.LARGE.jpg?auto=webp&frame=1&fit=bounds)

Force the wheels onto the motors' shafts and make sure they are well placed.

Use the four screws to mount the main body on the base.

Force the wheels onto the motors' shafts and make sure they are well placed.

## Step 7: Add an PVC Pipe to Be Able to Store More Balls
![12](https://cdn.instructables.com/F17/WNDE/H5TU9MEX/F17WNDEH5TU9MEX.LARGE.jpg?auto=webp&frame=1&width=525&fit=bounds)

If you want to be able to shoot more than two balls at a time you can add a PVC pipe on its top.

## Step 8: Second Part - Tilt Control
![13](https://cdn.instructables.com/FS6/5E38/H6738XMH/FS65E38H6738XMH.LARGE.jpg?auto=webp&frame=1&width=525&fit=bounds)

This second part is kind of optional but I recommend you to do it.

 lets you control the tilt of the cannon.

Gather the parts. As previously, I will divide the necessary parts in two groups again.

Fabricated parts:
    * Two Servo Supports
    *Servo extender
    *PVC Base
Other parts:
    * Servo
    *Two hinges
    *Bolts and spacers
## Step 9: Add the Hinges and Supports
![13](https://cdn.instructables.com/FJR/BZWO/H6738XMS/FJRBZWOH6738XMS.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)
![14](https://cdn.instructables.com/F8I/P04O/H6738XN7/F8IP04OH6738XN7.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)

Just put them on its place ;)
## Step 10: Add the Servo
![15](https://cdn.instructables.com/FFO/TCEU/H6738XNJ/FFOTCEUH6738XNJ.LARGE.jpg?auto=webp&frame=1&fit=bounds)
![16](https://cdn.instructables.com/FBS/RDZR/H6738XNP/FBSRDZRH6738XNP.LARGE.jpg?auto=webp&frame=1&width=318&fit=bounds)
![17](https://cdn.instructables.com/FVW/7ZG0/H6738XNQ/FVW7ZG0H6738XNQ.LARGE.jpg?auto=webp&frame=1&width=318&fit=bounds)

Use the screws to attach the supports and then mount the servo there.

In order to let the servo lift more the launcher you may use an extender as the one you can see on the photo.

## Step 11: Attach It to the Rest of the Launcher
![](https://cdn.instructables.com/F5X/NUW3/H6738Y99/F5XNUW3H6738Y99.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)
![](https://cdn.instructables.com/FA0/1J4H/H6738Y9B/FA01J4HH6738Y9B.LARGE.jpg?auto=webp&frame=1&width=600&fit=bounds)

Use nuts and bolts to attach the launcher to the two hinges.

## Step 12: Connect It to an Arduino
![18](https://cdn.instructables.com/FQH/OJWH/H6738YKZ/FQHOJWHH6738YKZ.LARGE.jpg?auto=webp&frame=1&fit=bounds)
![19](https://cdn.instructables.com/F6H/LROZ/H6738YL0/F6HLROZH6738YL0.LARGE.jpg?auto=webp&frame=1&width=503&height=1024&fit=bounds)

To control this device using an arduino you need two digital ports for the servos and other two for the motors.

You can use 4 ports, 2 for each motor, but how it is only needed to have the motors spining in one direction I decided to simply connect the other two to ground.

On the picture you can see the schematics and the arduino code is attached, use any motor driver you want.

## Step 13: Have Fun!
![20](https://cdn.instructables.com/FNF/OUBX/H6738ZBC/FNFOUBXH6738ZBC.LARGE.jpg?auto=webp&frame=1&width=525&height=1024&fit=bounds)


## 7. Observe in local market, online market and various labs of colleges and in and around your locality to find out relevant hints and ideas which can be helpfull for your project.
list out at least five such observations .
### Local market places:
1.Eleckzone :near KLE technological university, vidyanagar hubli.

2.Tweaklabs:over exploration lab,KLE university campus ,hubli.

3.Sunil electronics durgadbail.

4.Flipkart.


5.Online market places:
[amazon India](https://www.cart2india.com/balls/hyper-pet-ball-launcher-interactive-dog-toy-1-tennis-ball/00000000004334814523).
[flipkart](https://www.flipkart.com/quadstore-ultimate-learning-kit-arduino-uno-r3-professional-kit/p/itmeu9z6d3rdxa3g).

## 8.Calculate cost estimation
|Sl.no|Parts|Cost|
|-----|-----|----|
|1.|Aurdino & usb|920|
|2.|Stepper motor|235|
|3.|Servo motor|190|
|4.|Motor driver|220|
|5.|other components|400|
|total|1965|
## Articals related
1. [science buddies](https://www.sciencebuddies.org/science-fair-projects/project-ideas/ApMech_p052/build-ball-launcher)
Here is an article describing the problem and its objectives.
2.https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4879439/
Abstract
The aim was to evaluate the reliability of a newly-developed ball machine named 'Hightof', on the field and to assess its accuracy. The experiment was conducted in the collaboration of the 'Hawk-Eye' technology. The accuracy and reliability of this ball machine were assessed during an incremental test, with 1 min of exercise and 30 sec of recovery, where the frequency of the balls increased from 10 to 30 balls·min-1. The initial frequency was 10 and increased by 2 until 22, then by 1 until 30 balls·min-1. The reference points for the impact were 8.39m from the net and 2.70m from lateral line for the right side and 2.83m for the left side. The precision of the machine was similar on the right and left sides (0.63 ± 0.39 vs 0.63 ± 0.34 m). The distances to the reference point were 0.52 ± 0.42, 0.26 ± 0.19, 0.52 ± 0.37, 0.28 ± 0.19 m for the Y-right, X-right, Y-left and X-left impacts. The precision was constant and did not increase with the intensity. (e.g ball frequency). The ball velocity was 86.3 ± 1.5 and 86.5 ± 1.3 km·h-1 for the right and the left side, respectively. The coefficient of variation for the velocity ranged between 1 and 2% in all stages (ball velocity ranging from 10 to 30 balls·min-1). Conclusion: both the accuracy and the reliability of this new ball machine appear satisfying enough for field testing and training.
## PUBLICATIONS
1. https://www.researchgate.net/publication/321068298_Development_of_launch_mechanism_in_ball_shooting_machine_with_four_rollers
2. https://patents.google.com/patent/US8857419B2/en
3.Ball machine usage in tennis: movement initiation and swing timing while returning balls from a ball machine and from a real server.https://www.ncbi.nlm.nih.gov/pubmed/24790483
4.Serving to different locations: set-up, toss, and racket kinematics of the professional tennis serve..https://www.ncbi.nlm.nih.gov/pubmed/24790483
5.http://www.actawm.pb.edu.pl/volume/vol5no4/WOJCICKI_KULESZA_PUCILOWSKI_EN_2010_085.pdf

## Press
1.‘Robot’ umpire calls first professional baseball game with one hitch and no controversy.
2.https://theirfo.com/2020/01/21/dog-loves-to-play-with-his-automatic-ball-launcher/.

## Reference:
https://www.instructables.com/id/Arduino-controlled-Ping-Pong-Balls-Launcher/
https://bitbucket.org/xicombd/peopleshooter/src/default/
https://makezine.com/
https://www.freetronics.com.au/