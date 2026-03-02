The technical specifications describe the tools, frameworks and design choices used to implement the energy market simulation. The current architecture is built on Godot as its foundation. Assets used are ones we've made for this prototype. GDScript is used for most of the project, as its packaged with Godot. 

All development follows Git, a version-controlled workflow managed through GitHub. This is where we utilize branches to sandbox and test out different functionalities which the final MVP will consist of. GitHub supports iterative testing, collaborative coding and backups of code for clean and consistent development.

# System components 

We've decided that each building will have its own battery instead of batteries being their own component.

## Building
The building node is the core of the system, all the simulation is going to be done here. It handles it's own power consumption, power generation, battery, requesting of power, and deciding if it has enough power stored to share.


## Map
The map serves two main purposes; keeping all the buildings as children and keeping track of which .csv files exist and find which onces match a building closest when requested. It also displays the map itself.


## Power manager
The power manager is the global script responsible for handling requests for power, creating connections between buildings, terminating connections, as well as drawing the flow of energy between connections.



## Weather
The weather node is a global script that handles the calculation of solar power efficiency as well as handling the current time of day. 