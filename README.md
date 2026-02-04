# 🏭 CNC Automated Handling and Assembly System


📌 Overview

This project demonstrates an industrial automation system that integrates CNC machining with automated handling and assembly operations. The system is fully controlled using PLC logic and simulates a real manufacturing workflow including part processing, separation, positioning, assembly, and final product discharge.

⚙️ System Description

The system begins by automatically loading a raw object into the CNC machine. After processing, the CNC outputs two components in sequence:
1- Base Component – Released first and transferred to a fixed holding position.
2-Secondary Component – Released afterward and transferred to a pickup location.
Pushers are used to accurately position both components. A vacuum pick-and-place arm then picks the secondary component and places it onto the base component to complete the assembly. The finished product is then discharged automatically.

🔄 Process Flow
Object loading into CNC machine
CNC machining process
Sequential output of base and secondary parts
Base positioning using pusher mechanism
Secondary part routing to pickup area
Vacuum arm pick-and-place assembly
Final product discharge

🧠 Control System
The system is controlled using PLC logic to ensure:
Sequential operation control
Sensor-based feedback
Actuator coordination
Safety interlocks
Reliable cycle repetition

🛠️ Technologies Used
Siemens TIA Portal
PLC Programming
Industrial Sensors and Actuators
Pneumatic Pushers
Vacuum Pick-and-Place System
CNC Machine Integration

🎯 Project Objectives
Demonstrate CNC integration with industrial automation
Implement sequential control logic
Achieve precise part positioning and assembly
Simulate real manufacturing workflow
Showcase reliable automated production cycles

🏗️ System Components
CNC Machine
Conveyor / Transfer Mechanism
Pneumatic Pushers
Vacuum Robotic Arm
Sensors and Limit Switches
PLC Control Unit

📊 Applications
Automated manufacturing lines
CNC production systems
Industrial training and education
Smart factory demonstrations

👨‍💻 Developed By
MechaCore Engineering Team
Integrated Mechanical, Automation, and Embedded Systems Solutions
