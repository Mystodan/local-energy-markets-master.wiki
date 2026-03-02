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


# User interaction and control
The simulation must support interactive experimentation, enabling users to explore different scenarios, test model sensitivity, and observe the resulting energy dynamics.
## Controls
The user may interact with the simulation to change certain parameters and control it:

<table>
  <tr>
    <th colspan="2" align="left">Simulation control</th>
  </tr>

  <tr>
    <td><b>Environment</b></td>
    <td>
      Adjust parameters of the simulation environment 
      (e.g. number of buildings, efficiency rates, time speed, etc.)
    </td>
  </tr>

  <tr>
    <td><b>State controls</b></td>
    <td>
      Start, pause and reset the state of simulation.
    </td>
  </tr>

  <tr>
    <td><b>Map control</b></td>
    <td>
      Switch between simulating Sandefjord and Horten.
    </td>
  </tr>

  <tr>
    <td><b>Map statistics</b></td>
    <td>
      View real-time statistics on relevant city on:
      total production, consumption and efficiency.
    </td>
  </tr>
</table>

## UX design goals
The interface is designed for clarity and experiment-driven exploration:
<table>
  <tr>
    <th colspan="2" align="left">Design goals</th>
  </tr>

  <tr>
    <td><b>Accessibility</b></td>
    <td>
      Controls must be intuitive and easily accessible.
    </td>
  </tr>

  <tr>
    <td><b>Adaptability/Availability</b></td>
    <td>
      Feedback must immediately be available, adapting and reflecting changes in the system behavior and parameters.
    </td>
  </tr>

  <tr>
    <td><b>Complexity</b></td>
    <td>
      Complexity should be minimized unless the user requests advanced views.
    </td>
  </tr>

</table>

# Visualization and feedback
The simulation has to be visualized in a certain way to cut away unnecessary information unless its needed, following the principle of Occam's razor, where the simplest solution is usually the correct one. The interface needs to be simple, and utilize design choices for readability.
- Each building, or producer's energy state needs to be visualized, via color change. 
- A building receives a certain amount of energy based on needs, this has to also be visualized.
- Simulation progress and time of day needs visualization.

Taking that all into account, an interface like the used in Hybrid Toyota cars was in recommendation by our supervisor, and we were in agreement for how it fit our goals. Thus inpiring our own design.


<img src="https://toyotacanada.scene7.com/is/image/toyotacanada/Corolla-Hybrid-Battery" width="700" alt="toyota inspirational image"/><br>
https://toyotacanada.scene7.com/is/image/toyotacanada/Corolla-Hybrid-Battery
# Data management functionality
Due to uncertainty regarding dataset availability, the simulation has to be designed to operate with either real or mock data.

## Mock data generation
During testing the data is going to be unavailable, for sanity sake and for stress-testing the different functionalities for scalability, this involves:
- Testing algorithms for creating mocked cities for city size constraints.
- Testing amount of buildings allowed and optimizing code for performance. //comfortable amount (15.000) and lag (40.000).
- Mocking data to test parameters. Testing for sanity of data structures. (Allocating energy, updating UI, and testing manager scripts based on efficiency, drain, etc.)
## Mock data storage
Out of necessity we should also create other tools to facilitate better development, storing the mock of the necessary dataset is needed to start simulating with less dead time. 
- We can store configurations for each city in their own files.
- Logging has been implemented for further analysis

# Scalability and extensibility
As mentioned in @S.MDG we should be actively working on developing scalable software with the cities we want to simulate. 



A mockup of Sandefjord municipality populated with 32 real school buildings as well as an fake hospital has been implemented. This aims to give a good overview of the energy balance in a system with multiple producers and consumers, in addition to one high consumption hospital. // Kansjke flytt til senere?

The consumption of the school buildings are read from real data provided by Sandefjord municipality, however the system functions without it.

<table>
  <tr>
    <th colspan="2" align="left">Scalable features</th>
  </tr>

  <tr>
    <td><b>Dataset loading</b></td>
    <td>
      The architecture is going to support: adding new cities, and loading of datasets.
    </td>
  </tr>

  <tr>
    <td><b>Prefabs</b></td>
    <td>
      New prefabs for buildings/producers (e.g. solar farms, battery storage) should be able to be added with little refactoring required.
    </td>
  </tr>


</table>


# Constraints and assumptions 
To ensure that the system remains focused, implementable within the course timeframe, and aligned with available data, several constraints and assumptions have been introduced into the system design. This lists our current boundaries and limitations of our system:

<table>
  <tr>
    <th colspan="2" align="left">System constraints</th>
  </tr>

  <tr>
    <td><b>Simplification</b></td>
    <td>
      Weather has to be simplified due to scope. <br>
      Network transmission loss is not going to be modeled.
    </td>
  </tr>

  <tr>
    <td><b>Availability</b></td>
    <td>
      Only local distribution of energy is implemented.
    </td>
  </tr>


</table>

Because the goal of this project is to demonstrate the conceptual feasibility of local energy markets—rather than to deliver a fully validated energy engineering model—certain complexities of real-world energy distribution are intentionally excluded. These simplifications allow the simulation to remain performant, transparent, and easy to extend in future iterations.

The constraints also reflect practical restrictions related to data availability, technical scope, and the maturity of the prototype. As the overarching USN project evolves, many of these assumptions may be replaced with more detailed models, expanded datasets, or regulatory considerations.