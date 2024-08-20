The features implemented in the CADMAS-STR are summarized in the table and figure below. The examples provided in the documentation provide guidance to the user through the available tested features.
1. CADMAS and STR are executed in parallel. The method of parallel computation is MPMD Multiple Program MultipleData
2. CADMAS receives the nodal displacement of the structure from STR, calculates the change in cell porosity, and calculates the pressure on the surface of the structure by interpolating the cell pressure and sends it to STR
3. STR receives the pressure on the surface of the structure from CADMAS and performs dynamic analysis using it as a load, and sends the resulting nodal displacement to CADMAS

<img width="432" alt="cadmas-STR" src="https://github.com/user-attachments/assets/4b2bb301-f428-47d7-a90c-5d6f6e0c9d57">

