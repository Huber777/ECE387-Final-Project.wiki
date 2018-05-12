### By Yuhan Hu
*  Introduction
      * This final project is designed to enhance the midterm project, the simple automatic pet feeder. In the midterm project, the pet feeder has the capability to scroll out the pet food using 3D printed auger once the pressure sensor is pressed. At the same time, the LED will light up and the quantity of pet food will display on the LCD screen. In this final project, the goal is to make enhancement based on the pressure determined pet feeder. The pet feeder upgrade with a countdown timer module. At the same time, the impractical pet feeder which have to connect to the computer to get power supply was also build up with battery. 
 * Inpiration
      * As the same as the midterm pet feeder, the new idea of countdown timer function is also inspired by my friends. People who in college or workplace have to study or work. The pet will be left at home. In this way, people usually can only feed their pet in morning and evening. It’s a great idea to have a countdown timer on the pet feeder if the pet owner do not want their pet eat too much using pressure determined pet feeder.
 * Capability
      * The desired automatic pet feeder should be able to provide fresh food in two modules which include the force sensor module and countdown timer module. In the force sensor module, when the pet come to the pet feeder and press on the force sensor, there will be food come out with indicator bulb light up. At the same time, the LCD screen would display the how many food screw out. In the countdown timer module, it can set up a time to countdown. For instance, if the pet owner wants pet to have the food after 4 hours. The owner may input 4 hours by pushbutton and the Arduino can start to countdown the time. And when the countdown is over, the Arduino will set the auger to screw out the pet feed. 
 *  Component 
      * 1 Arduino Mage Mirocontroller
      * 1 Stepper Motor
      * 1 Force Sensor
      * 1 3D printed Auger
      * 1 LCD Screen 
      * 6 Pushbutton
      * 1 Breadboard
      * Wires
 *  Circuit
![](https://github.com/Huber777/ECE387-Final-Project/blob/master/Final%20Circuit.png)
 *  Design
      * Force Sensor Module
        * To develop the force sensor module, there are one input and two outputs. The input is the force sensor that when it senses the force on it, it will send a force value back into the Arduino board. There is a threshold value which is found to be 50 between the sensor pressed or not. Once the Arduino get the force value larger than a constant 50, it will call two outputs to work. The stepper motor will start to work with a LED indicator light up, rotate in a certain degree which can be adjust due to pets’ appetite. At the same time, the program in the Arduino board would count the times that pet have, then you can get the feed quantity displaying on the LCD screen, the other output.
      * Countdown Timer Module
        * To develop the countdown timer based on Arduino, there are 4 pushbutton were set up to input the initial time to countdown. 3 of the pushbutton are in charge of the hour, minute, and second separately. There is one more pushbutton for start counting. 
      * Module switch
        * There are two pushbutton to choose the module.
![](https://github.com/Huber777/ECE387-Final-Project/blob/master/Block%20Diagram.png) 
 *  Demo Video
      * [Demo Video](https://www.youtube.com/watch?v=5DFkB5JPIM4)
 *  Known Issue
      *  Fixed Issue
         * In the countdown timer module, 
      * Unfixed Issue
         * The 9 volts battery sometimes may not supply the power to rotate the 3D printed auger when the pet feeder is full of pet food. 
 *  Future Enhancement
      * The power supply issue can be fixed by using a higher power motor or higher power battery. 
 *  Conclusion
      * The Arduino based automatic pet feeder is mean to bring convenience to people who have pet. With this automatic pet feeder, the pet owner do not have to worry about there is no food for pets when they are not at home. Basically this pet feeder has two module that are determined by force and countdown timer separately. A lot of people want to keep a pet at home, but they have uncertainty about if they can take care the pet well. With this Arduino based automatic pet feeder, their scruple can be solved. 
 *  Reference
      * (2017, October 09). Automatic Arduino Powered Pet Feeder. Retrieved March 16, 2018, from https://www.instructables.com/id/Automatic-Arduino-Powered-Pet-Feeder/
      * Arduino Lesson 16. Stepper Motors. (n.d.). Retrieved March 16, 2018, from https://learn.adafruit.com/adafruit-arduino-lesson-16-stepper-motors/arduino-code
      * Tutorial45. “Arduino Projects: Building an Arduino Countdown Timer.” Tutorial45, Tutorial45, 21 Oct. 2017, from tutorial45.com/building-an-arduino-countdown-timer/.
      * “Arduino Line Follower Robot Code and Circuit Diagram.” PIC Microcontroller PICF877A ADC Tutorial Using MPLAB and XC8, circuitdigest.com/microcontroller-projects/line-follower-robot-using-arduino.
