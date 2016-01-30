After pressing 'c' to calibration, press 'e' to elbow angle calibration.
Then you'll be asked in a menu what you want to do.

The option number [1](#acquiring-data)  is to acquire data to calibration;<br>
the number [2](#testing-calibration) is to test the values;<br>
the number [3](#saving-parameters-in-arduino-eeeprom) to save data in EEEPROM;<br>
and number [4](#reading-the-parameters-already-saved-in-arduino-eeeprom) to read the data in EEEPROM;<br>
-1 exits the elbow menu to the general calibration menu.

***

###Acquiring Data

After pressing 1, you will make the following routine

1. Send '0'
2. Turn the turnbuckles until the cable is with enough tension and the angle measured in the protractor is 40º
3. Write down the Vpot value printed in the output
4. Send a value (usually between '40' and '50') **TAKE NOTE MAXIMUM POSSIBLE EXTENSION OF MOTOR PISTON**
5. If after descending angle is not 120º, send a lesser value, until angle is lesser than 120º and go to step 4 using a different value than used in previous tries
6. Write down the last value you sent and the Vpot value printed in the output
7. Send a value till angle measured in protractor is greater than 120º **TAKE NOTE MAXIMUM POSSIBLE EXTENSION OF MOTOR PISTON**
8. Send a value (usually between '40' and '50') **TAKE NOTE MAXIMUM POSSIBLE EXTENSION OF MOTOR PISTON**
9. If after ascending angle is not 120º, send a greater value, until angle is greater than 120º and go to step 8 using a different value than used in previous tries
10. Write down the last value you sent and the Vpot value printed in the output

Using the values you wrote down is possible to create a table

| PWM 	| Vpot 	| Angle 	|
|-----	|------	|-------	|
|  0  	|   B  	|   40  	|
|  D  	|   E  	|  120 _descending_ 	|
|  G  	|   H  	|  120 _ascending_ 	|

Where B is the value you wrote in #3, D/E what you wrote/read respectively in the last time you made step #4 and G/H  what you wrote/read respectively in the last time you made step #8.

Then send '-1' to exit to elbow calibration menu.

***

###Testing Calibration

After pressing 2, write G,D,120,40,H,E,B,"desired_angle" to test the calibration.

Then send '-1' to exit to elbow calibration menu.

***
<!---
##Changing Data in Arduino program (OLD VERSION)


In _arm_tests.ino_ change the values you have found in calibration

\#define FULL_OPEN_ELBOW  **G**

\#define FULL_OPEN_COMPEN  **D-G**

\#define FULL_CLOSE_ELBOW   0

\#define MAX_ELBOW_ANGLE 120*PI/180

\#define MIN_ELBOW_ANGLE 40*PI/180

\#define ANGLE_VPOT_MAX    **H**
     
\#define ANGLE_VPOT_COMPEN  **E-H**

\#define ANGLE_VPOT_MIN   **B**

***
 ---> 
###Saving Parameters In Arduino EEEPROM 

After pressing 3, send G,D,120,40,H,E,B or send '-1' to exit

Then you will be prompted if you are sure of these values. Don't worry if you wrote wrong values, just send 'n' and rewrite them calmly.

After sending 'y' you will be alerted that the values were saved and loaded to the system, then you will be back to the elbow calibration menu.

***
###Reading the Parameters Already Saved In Arduino EEEPROM 

After pressing 4, you will see the parameters saved in the EEEPROM.

