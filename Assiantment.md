Q.1] Find the torque required by the motor to pull the mass m.

Given Data : 

Pulley Diameter d = 10 cm

Box is in the shape of solid cuboid made up of wood with below dimensions :-

L = 5cm

B = 5cm

H = 3cm

Coefficient of friction u between surfaces is 0.4

Force of acceleration on the box = 10N

Angle at which the box is pulled = theta = 30°

Material on which the box is pulled = Metal Frame.

Solution :- Governing Equation : 
            
 F = u*Fa + m*g*(sin(theta) + u*cos(theta))

m is unknown,

 To find m ., m = L*B*H*roah
 m = 5*5*3*1
 m = 75 grams 
 m = 0.075 kg.
 As we know m, we can find F

 F = 0.4*(10) + 0.075*(9.81)*(sin(30) + 0.4*cos(30))
 F = 4 + 0.73575*(0.5 + 0.346)
 F = 4.640 Newton

 Formula to find Torque
 T = F*(d/2)
 T = 4.640*(0.1/2)
  T = 0.232 Newton/meter

  T = 0.232*100/9.81 kg/cm

  Therefore : Torque = 2.364 kg/cm

Find the power requirements to run the equipment's given in the question.

1.] Three Servo Motors (Tower Pro SG-90).

     550*3 = 1650 mili amps or 2.75A at 5 volt. We need at least a 5v 2 amp supply.
     2A depending on how much torque is needed. But if you want the full potential power, 
     then a 5 volt 2 amp supply does the job.

2.] Two DC geared motor of 300RPM, 12 volts.

     Two DC geared motor of 300RPM, 12 volts require 12 volts 2 amps of dc power supply,
     even 1 amp works but as we are using 2 motors and even there some torque on the shafts 
     of the motors 2 amps is required.

3.] Arduino Uno (AT mega 328P).

     The current consumption in Arduino Uno (AT mega 328P) is about 26uA at 5V and 21uA at 3.3V.

4.] 2 PIR Sensors.
 
      The PIR motion sensor can work with at least 5V. However, the voltage may not be enough for 
      the L78L05 voltage regulator to work reliably depending on your power supply. The datasheet 
      indicates that the dropout voltage is about ~1.7V to ~2.0V. Therefore, the PIR motion sensor's 
      minimum voltage of about ~6.7V to ~7.0V is needed.