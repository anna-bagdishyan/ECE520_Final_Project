# ECE520 Final Project - Robot Arm

## Objective
The objective of this project was to design a robot arm with a claw that can pick up an object and place it in another location using a joystick and switch controls.

## Background and Methodology
This project uses a custom AXI4-Lite peripheral, SPI communication, and PWM to control a robotic arm with a claw. The arm uses four servo motors, with one rotating the base, one moving the shoulder, one controlling the wrist, and one opening and closing the claw. A Pmod JSTK2 joystick is used to provide movement input, and the switches SW0-SW3 on the Zybo Z7 board determine which servo is controlled. 

The joystick communicates with the FPGA programmable logic through SPI, which is implemented in Verilog. The joystick's X and Y positions and the switch states are accessible through the Zynq processing system through a custom AXI4-Lite peripheral. A C application in Vitis reads the values and calculates the PWM pulse widths for each servo based on the joystick input. SW0 controls the base using the joystick's X-axis, and SW1, SW2, and SW3 control the wrist, shoulder, and claw using the Y-axis. The joystick's distance from its center also determines how quickly the servo's positions change. 

The custom AXI4-Lite peripheral uses memory-mapped registers to exchange data between the PS and PL. The PS reads the joystick positions, SPI status, and switch states from the registers and writes the calculated PWM pulse widths to separate registers for each servo. The register map is shown in Table 1.

Using CAD and manufacturer STEP models of Hitec HS-485HB servos, spoke horns (6 legs), and the Zybo Z7 board, all parts of the CAD were designed to ensure each 3D printed part will actually fit and assemble correctly. Once everything was assembled in CAD, it was opened in SolidWorks to verify that parts had full range of motion. The structure was 3D printed using PLA. The robot arm has a claw, base, wrist, and shoulder, and includes an upper and forearm of 90mm and 80mm. 

Each servo is placed into a 3D printed cradle where it is held by M3 screws with nuts and ears. Servos drive parts with a horn shaped pocket where M2.5 screws in the horn leg along with the horn shape turn the part. A shoulder link and wrist link both use two flat plates. One plate of the link is fastened to a servo horn, and the other side is supported on a pivot with an M3 bolt. The servo cradle for the next servo in the chain also supports the two link plates, so that each link acts as a rigid box rather than only supported on a servo shaft. A servo is at the base to turn a 100mm table that supports the shoulder, and a riser lifts the shoulder for the claw to grip down to the table. A claw servo is attached to the claw cradle and drives the claw, and one jaw of the claw is permanently fastened. It was sized for gripping 25mm test cubes. The arm and Zybo board are placed side by side on standoffs from the base plate.

| Register | Offset    | Description |  Access
| -------------   | ----------- | ----------- | -----------
| slv_reg0  | 0x00 | Joystick sampling enable | R/W
| slv_reg1  | 0x04 | SPI Status | R
| slv_reg2  | 0x08 | Joystick X Position | R
| slv_reg3  | 0x0C | Joystick y Position | R
| slv_reg4  | 0x10 | Switches and BTN0 | R
| slv_reg5  | 0x14 | Base PWM | R/W
| slv_reg6  | 0x18 | Shoulder PWM | R/W
| slv_reg7  | 0x1C | Claw PWM | R/W
| slv_reg8  | 0x20 | Wrist PWM | R/W

Table 1 - Register map of the custom AXI4-Lite peripheral

## System Architecture
<img width="441" height="441" alt="blockdiagram3" src="https://github.com/anna-bagdishyan/ECE520_Final_Project/blob/main/Screenshots/block_diagram.png" />

## Interfaces and Peripherals
| Function | Pin    |
| -------------   | ----------- 
| Servo selection  | SW0-SW3 
| Servo reset  | BTN0 
| SPI CS, MOSI, MISO, SCK  | JE1-JE4 
| Joystick GND, VCC  | JE5, JE6 
| Base PWM  | JC1 
| Shoulder PWM  | JC2 
| Wrist PWM  | JC3 
| Claw PWM  | JC4 

AXI4-Lite was used for communication between the processing system and the programmable logic, SPI for communication with the joystick, and PWM to control the position of each servo. GPIO is used to read the four switches and the reset button, and the values were monitored through the serial terminal. 

## Verification and Testing
To verify the design, the serial terminal in Vitis was used to monitor the joystick values to ensure that SPI communication for the joystick readings were successful. The servo motors were also tested individually to ensure that the correct switches were associated with the servos. 

When assembling the robot arm, a problem was encountered with the weight. The arm successfully moved before attaching the claw. However, once the claw was attached to the rest of the arm, the shoulder servo could no longer handle the uneven weight, causing the shoulder to fall out of place. The claw grabbed the object successfully, but was not able to be attached to the rest of the arm without the base of the arm being held in place to stabilize it. Without the claw attached, the servos worked individually and together as intended.

## Video Demonstration
[Demonstration Video Result](https://drive.google.com/file/d/1EZLYt5P9TigBdIJW1LOoTpaO5_FEQ_a3/view?usp=sharing)

