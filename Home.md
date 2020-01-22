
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