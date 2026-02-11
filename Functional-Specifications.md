The functional specifications define the behaviors, system requirements, and operational objectives of the local energy market simulation. This simulation is designed to model the production, consumption, and redistribution of energy across municipalities such as Horten and Sandefjord. By representing buildings as dynamic energy producers and consumers, the system provides a real-time visualization of energy flows and supports experimentation with different operational parameters.

The following sections outline the essential functions necessary to simulate realistic local energy markets, ensuring that the model is flexible, extensible, and grounded in real-world constraints. These specifications guide both the architectural design and implementation of the simulation.

# Core simulation functions
At the core of the system lies the energy model, which governs how each building behaves within the simulation. Buildings are treated as autonomous entities with unique production and consumption profiles. 

Even buildings without production capacity can participate in the system by receiving redistributed energy. The simulation must capture the following essential elements:



<table>
  <tr>
    <th colspan="2">Essential Definitions</th>
  </tr>
  <tr>
    <td>Energy Production</td>
    <td>Each producer(building) generates energy based on efficiency and external factors; such as time of day and partial weather conditions.</td>
  </tr>
  <tr>
    <td>Energy Consumption</td>
    <td>Each unit consumes energy proportionally to its activity level or demand model, so far we've implemented modifiers for buildings which represent these factors.</td>
  </tr>
  <tr>
    <td>Balance Tracking</td>
    <td>The system continuously tracks the buildings energy balance, comparing their consumption over production to determine their surplus or shortage. </td>
  </tr>
  <tr>
    <td>Dynamic Parameter Adjustment</td>
    <td> The Buildings Properties stay the same yet the amount of energy produced vs consumed changes dynamically based on certain conditions, in real time as the simulation runs. </td>
  </tr>
</table>

  <img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/1459fe7f-e6f5-4458-ba0d-49d6b066f3fc.jpg" >
