 <img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/NodeDiagram.png" width="500">

# Internal class/scene structure in Godot

This section describes the internal class and scene structure that governs how the simulation operates within the Godot engine. It explains the interactions between core components and outlines key event sequences, such as power requests and time progression, that drive the behavior of the local energy market.

<table>
  <tr>
    <th colspan="2">Key definitions</th>
  </tr>
  <tr>
    <td> <img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/BuildingStructure.png" width="700"></td>
    <td>The hierarchy over the building node, which as mentioned in <a href="https://github.com/Mystodan/local-energy-markets-master/wiki/Technical-Specifications#system-components"> Technical Specifications - System Components </a>, handles it's own power consumption, power generation, battery, requesting of power, and deciding if it has enough power stored to share. The node also contains a small panel, that appears over the building, which displays some of the buildings statistics.</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/BuildingInspector.png" width="700"></td>
    <td>The building properties is implemented through Godot inbuilt inspector, with values and groups added for fine tuning and testing. Accessible through the scene view, and clicking on the building directly or through the building hierarchy as seen in the Key Definition above.</td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/SandefjordMapStructure.png" width="700"></td>
    <td>The node hierarchy over a city, namely Sandefjord city in this example, and the one we've been supplied the dataset for. Here it shows each School administered by the Municipality of Sandefjord. This is the standard structure we've gone for, if more structuring is needed its easily reformatted in Godot. </td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/MainStructure.png" width="700"></td>
    <td> This is the main scene node hierarchy, technically the main GUI node container aswell. Each visual box containing labels belonging to different main components needing proper visualization. </td>
  </tr>
</table>

## Energy generation in relation to time
Key Definition 1 mentions the hierarchy of buildings aswell as how it works to begin with, however the functionality of how a building generates energy can be explained as a function using a curve, which takes in time and gets efficiency based on the time. This means that when the sun is up in time the efficiency of the power generating buildings improve and vice versa. This curve can be changed based on seasons and is adjustable. The figure below is a simplification to that principle.
<img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/PowerCurve.png" width="800">

## Power request data flow diagram example
<table>
  <tr>
    <th colspan="2">Key definitions</th>
  </tr>
  <tr>
    <td> 
<ul>
    <li> Hospital sends request for power to the power manager </li>
    <li>The power manager sends request for power to all buildings </li>
    <li>Buildings respond with wether they have excess power or not </li>
    <li>The power manager responds to Hospital with which building it is receiving power from, as well as confirming that connection with the selected building </li>
</ul/
</td>
    <td><img src="https://raw.githubusercontent.com/Mystodan/local-energy-markets-master/main/wiki-images/PowerRequestFlowChart.png" width="300"></td>
  </tr>



</table>
