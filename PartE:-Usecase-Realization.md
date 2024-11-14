Sequence diagram for the UC2.

![image](https://github.com/user-attachments/assets/11b8f6ef-f6ef-49c3-b14a-d7d0622f1667)


###Use of GRASP in the Design for UC2: Control Spaceship:

In the "Control Spaceship" use case, the System is responsible for processing the player's input to control the spaceship’s movement in real-time. Upon initialization of the game, the System sets up the player’s spaceship and assigns it initial coordinates within the game world. According to the GRASP Creator pattern, the System creates and manages the Spaceship object, as it is responsible for controlling game objects and interpreting player actions.

When the Player initiates a control action (such as pressing a movement key or moving the mouse), the System detects this input and calculates the appropriate movement direction and speed for the Spaceship. Based on the Information Expert principle, the System is well-suited for this role because it has knowledge of the game’s state and access to all player inputs. The System then updates the Spaceship's position based on these calculations. This follows the GRASP patterns of High Cohesion and Low Coupling, as the System centralizes all movement-related logic, reducing dependencies on the Spaceship.

The Spaceship itself is designed to act as a passive object in this model, only updating its position when directed by the System. This aligns with the GRASP principle of Indirection, as the System serves as an intermediary between the Player’s input and the Spaceship's actions, isolating the Spaceship from the direct handling of input events. Additionally, the Spaceship maintains its position and state but relies on the System to process control inputs, supporting High Cohesion by keeping each component focused on a specific role.