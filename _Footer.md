digraph StackingMachine {

node [shape=box];

A [label="STACKING MACHINE"];

B [label="Power & Actuation"];
C [label="Lifting Mechanism"];
D [label="Material Handling"];
E [label="Gripping / Holding"];
F [label="Control System & Interface"];

A -> B;
A -> C;
A -> D;
A -> E;
A -> F;

B1 [label="Electric motor"];
B2 [label="Hydraulic actuators"];
B3 [label="Pneumatic actuators"];

B -> B1;
B -> B2;
B -> B3;

C1 [label="Hydraulic cylinder"];
C2 [label="Screw jack"];
C3 [label="Chain drive"];
C4 [label="Rack and pinion"];

C -> C1;
C -> C2;
C -> C3;
C -> C4;

D1 [label="Conveyor belt"];
D2 [label="Roller conveyor"];
D3 [label="Robotic arm"];
D4 [label="Sliding tray"];

D -> D1;
D -> D2;
D -> D3;
D -> D4;

E1 [label="Mechanical gripper"];
E2 [label="Vacuum suction"];
E3 [label="Magnetic gripper"];
E4 [label="Clamp system"];

E -> E1;
E -> E2;
E -> E3;
E -> E4;

F1 [label="Manual switch / panel"];
F2 [label="PLC / MCU control"];
F3 [label="Remote control"];

F -> F1;
F -> F2;
F -> F3;

}