![](https://github.com/ethbond/Advanced-Drone-Prefab/blob/master/Images/Home_Image.png)

The Advanced Drone Prefab or ADP is a Drone model for the Unity game engine, aimed at being a common element in research tasks requiring an accurate multi-rotor model. The ADP has been developed as part of the CUEDOS project, a project aimed at creating a common toolbox for UAV research in Unity to increase productivity.

The ADP was developed for applications where an accurate model of multi-rotor performance with regards to speed, manoeuvrability, and endurance is required. Examples of such applications are aerial cinematography, drone racing, and rapid response emergency drones. ADP is suitable for experiments which require a model of the powertrain, which is defined as including:

*	Battery
*	Propellers
*	ESCs
*	Motors

The model is less suited towards simulations where the performance of the aircraft is not of interest. An example would be a delivery drone simulation examining flight corridors and deconfliction. While on the contrary, a delivery drone simulation looking at the practical delivery distances with regards to aircraft endurance and range would find benefit in using the advanced drone prefab.

The advanced drone model is constructed out of components which closely represent the responsibilities and behaviours their physical world counterparts would conduct. All the components are connected through the `Drone_Configuration` class, which serves as a hub for passing variables from component to component, and as a single point of user input.  A system architecture diagram of the Advanced Drone Prefab is shown below:


![](https://github.com/ethbond/CUEDOS/blob/master/Images/ADP%20System%20Architecture%20Diagram.png)
_A system architecture diagram of the advance drone prefab, showing components and their input/output variables. Definitions of nomenclature are given in the boxes to the left._

## Reporting Bugs & Issues
The ADP was developed by Ethan Bond, and can be contacted through:
Ethan.Bond@manchester.ac.uk
