7.1 MOTOR SIZING CALCULATIONS

ASSUMPTIONS:

Total mass of rope walking robot = 1.5 kg

Acceleration due to gravity, 

Coefficient of friction between wheel and rope = 0.35

Radius of pulley/wheel = 25 mm = 0.025 m

Factor of Safety (F.O.S) = 2


***


TOTAL LOAD CALCULATION:

W = m * g

W = 1.5 * 9.81 = 14.7  N


***
FRICTIONAL FORCE REQUIRED:

F = u * W

F = 0.35 * 14.7 = 5.15  N


***

TORQUE REQUIRED:

T = F * r

T = 5.15 * 0.025 = 0.129 N-m



***


TOTAL TORQUE (INCLUDING F.O.S):

T(required) = 0.129 * 2 = 0.258 N-m


***

MOTOR SELECTION:

The motor used is a Johnson DC geared motor (10 RPM).

Rated Voltage = 12V

Rated Torque ≈ 1 N-m

Rated Current ≈ 600–800 mA


Since the motor torque is greater than the required torque, the motor is suitable for the application.



***


THEREFORE:
The Johnson 10 RPM DC geared motor is selected as it provides sufficient torque to move the rope walking robot safely with adequate factor of safety.


***


7.2 ADAPTER CALCULATIONS

POWER SUPPLY REQUIREMENTS:

MOTOR SUPPLY:

Number of motors = 1

Voltage = 12V

Current per motor ≈ 0.8A


I(total) = 0.8 * 1 = 0.8 A

With safety margin,

12V – 2A Adapter is selected


***

CONTROL CIRCUIT SUPPLY:

ESP 32 Controller ≈ 100 mA

Ultrasonic Sensor ≈ 30 mA

Relay  ≈ 70 mA


I(total) = 0.2A

5V – 1A Adapter is selected



***


FINAL CONCLUSION:

The rope walking robot uses Johnson 10 RPM DC geared motors which provide high torque at low speed.
A 12V–2A adapter is used to power the motors and a 5V–1A adapter is used for control electronics, ensuring stable and safe operation.