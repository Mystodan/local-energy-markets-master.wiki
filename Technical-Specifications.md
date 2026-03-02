The technical specifications describe the tools, frameworks and design choices used to implement the energy market simulation. The current architecture is built on Godot as its foundation. Assets used are ones we've made for this prototype. GDScript is used for most of the project, as its packaged with Godot. 

All development follows Git, a version-controlled workflow managed through GitHub. This is where we utilize branches to sandbox and test out different functionalities which the final MVP will consist of. GitHub supports iterative testing, collaborative coding and backups of code for clean and consistent development.

# Technologies used

<table>
  <tr>
    <th colspan="2">Simulation Development</th>
  </tr>
  <tr>
    <td>Godot 4.5.1</td>
    <td>Framework for application, used for simulating energy market. Provides real-time scene management, engine for scripting- and UI- development and management.</td>
  </tr>
  <tr>
    <td>GDScript</td>
    <td>Godot's scripting language.</td>
  </tr>
  <tr>
    <td>GitHub</td>
    <td>Version control, issue tracking through a kanban-like issue board with integrations, MVP development and sandbox through branches. </td>
  </tr>
  <tr>
    <td>VS Code / Godot Editor</td>
    <td> Interface for primary development, the environment. </td>
  </tr>
<tr>
    <th colspan="2">Project Management</th>
  </tr>
  <tr>
    <td>Discord</td>
    <td>Communications tool used for project management and daily scrum + weekly sprint.</td>
  </tr>
  <tr>
    <td>Zoom</td>
    <td>Communications tool used for supervisor meetings.</td>
  </tr>
  <tr>
    <td>Obsidiann/ Triliium Notes</td>
    <td>Note writing tool. </td>
  </tr>
  <tr>
    <td>draw.io</td>
    <td> Security-first diagramming for teams. Used for diagramming. </td>
  </tr>
</table>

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