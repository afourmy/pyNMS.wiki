# Introduction

Netdim is a network modeling and automation software.

A network in NetDim is made of network devices (routers, optical switches, antennas, etc) and links.
There are four layers of links:
- the physical layer: ethernet and optical (WDM) links
- the layer 2 (optical channel (OCh), LACP LAG)
- the layer 3 (pseudowires (L3 VPN), BGP peering)
- the traffic layer (links carrying a traffic flow in Mbps)

Devices can be grouped together in an Autonomous System (AS). An AS is a set of devices exchanging routing and signalization messages to carry the incoming traffic. The path of a traffic flow inside an AS depends on the protocol of the AS. The three main IGP have been implemented so far: RIP, OSPF, and IS-IS.

# Getting started

The main menu in NetDim is made of five sub-menus: Creation, Routing, Drawing, Display and View.

- The 'Creation' menu allows the user to switch between the two main modes: the object creation mode, and the selection mode. 
  The panel at the top controls the selection process: clicking on the blue cross activates the "Selection mode", used for selecting and moving the nodes on the canvas. Whenever an object is selected, it is highlighted in red. On the right, three boxes controls which type of object can be selected: nodes, links, shapes, or any combination of those.

  The middle panel contains all subtypes of nodes and links. Clicking on any object in this panel activates the "Creation mode": for a node, a single left-click on the canvas creates a new object; for a link, pressing left-click allows the user to draw a line from the source node to the destination node of the link.

  The 'Creation' menu also includes the 'Graph generation' panel at the bottom. Four topologies are available: tree, star, full-mesh and ring. Upon clicking on a topology, a window pops up for the user to define the dimension of the topology, and the type of nodes to be created.
  For a tree, the dimension is the number of layers, while for any other topology, the dimension is the total number of nodes.

  Some mouse bindings are always available, whether in selection or creation mode:
  * The mouse scroll is used for zooming and unzooming the view
  * Upon clicking on the right-click button, a menu is generated (node menu if on a node, general menu otherwise)
  * The right-click button, if held down, allows the user to move the view in any direction

- The 'Drawing' menu contains:

  * A panel to execute a force-based drawing algorithm. 
A drawing algorithm aims at placing all nodes in a visually optimal fashion, for the user to better comprehend how the network is organized. Drawing algorithms can be applied a either all nodes displayed on the canvas, or a subset of nodes if a selection exists at the time the algorithm starts.

    The main idea behind graph drawing algorithm is to assign forces to nodes and links and try to minimize the energy of the resulting system:
    * Nodes are considered electrically charged particles and assigned to Coulomb force to repulse each other
    * Links are considered springs, and the two remote ends of the link are attracted, following the Hooke's law principle

    The parameters used by the algorithm can be modified by the user in the Drawing panel:
    * Coulomb factor: constant of the Coulomb law: it is the strength of the repulsion force.
    * Spring stiffness: constant of the Hooke's law (F = kX, where k is the spring stiffness). The higher it is, the more compressed the spring are.
    * Equilibrium length: length of the spring at the equilibrium state, when the spring is neither compressed nor stretched.

    When the algorithm is being executed, the display is updated in real-time for the user to see how the nodes' position evolve. Parameters can also be modified in real-time: the change will be instantly taken into consideration.

  * A panel to draw 'shapes'. A shape object can be an oval, a rectangle or a text label. Shapes can be drawn anywhere on the canvas.

- The 'Display' menu contains three panels:

  * The top panel controls the multi-layer display: the multi-layer button allows the user to switch between regular and multi-layer display. Next to this button, the 'L1/L2/L3/L4' defines whether a layer should or shouldn't be displayed.
For instance, if the L2 button is unticked, all layer-4 objects will be removed from the canvas: that includes switches (both Ethernet and WDM switches), optical channel and LACP LAG.

  * The middle panel controls the per-subtype display. If a button is pressed (it is sunken), the corresponding objects are displayed. If it is raised, the objects are not displayed.

  * Finally, the bottom panel controls the per-type and per-subtype labelling: it allows the user to define which property is to be displayed as a label for a given type or subtype of object.

- The 'View' menu allows the user to switch between the different view and coordinates system.

  There are three types of view in NetDim:
  * The network view, where all network devices are displayed.
  * The site view, where all sites are displayed. A site can be either a location (like a building, or any geographical location)
  * The view inside a site, called the 'insite view', where all site objects are displayed.

  The top panel of the view menu contains two buttons, to display either the network view, or the geographic view.
  In site view, double-clicking on a site will open the 'insite view'.

  The second panel is used to switch between coordinates: each object has three sets of coordinates:
  * The geographical coordinates (longitude and latitude), to display the nodes on the map, where they are physically located
  * The logical coordinates, to display coordinates 
  * The site coordinates: 
  

# Features

## Graph visualization

The first step to network modelization is graph visualization. One way to visualize a network is to locate all devices on a map. However, this can only be done if we have all GPS coordinates: it is rarely the case. Instead, NetDim relies on graph visualization algorithms to display the network.
Two spring-layout algorithms are implemented: 
- Eades algorithm
- Fructherman-Reingold algorithm

On a 4-layer deep tree which nodes are initially drawn at a random position on the canvas, the algorithm converges within a few seconds to a visually pleasing tree shape.

![Graph visualization](https://github.com/mintoo/networks/raw/master/Readme/visualization.PNG)

## Saving and import/export

Projects can be saved to an excel or a csv format. This can also be used to import an existing network into NetDim.

![Excel project](https://github.com/mintoo/networks/raw/master/Readme/xls_import.PNG)

It is also possible to import graphml files from the [Topology Zoo] (http://www.topology-zoo.org/). The Topology Zoo gathers information about existing networks. All files are provided in the Workspace Folder.
As an example, this is the topology of the RENATER network in France, in 2010:

![Graphml Impport](https://github.com/mintoo/networks/raw/master/Readme/RENATER.PNG)

## AS Management

Nodes and trunks can be added to an AS by selecting them on the canvas, with the right-click menu. The AS topology is displayed in the "AS Management" panel. This window is also used to create and manage areas.
Routes are created between every couple of "edge nodes", in order to prevent the creation of too many routes.

![AS Management](https://github.com/mintoo/networks/raw/master/Readme/domain_management.PNG)

## Routing algorithms

Four algorithms have been implemented to find the shortest path between two devices:
- Dijkstra algorithm
- Bellman-Ford algorithm
- Floyd-Warshall algorithm
- Shortest path with linear programming (GLPK)

However, a shortest path algorithm is not enough to find the path of a traffic flow inside a network, because:
- a router is capable of load-balancing the traffic among several equal (OSPF) or unequal (IS-IS, EIGRP) cost paths.
- multi-area topologies can lead to suboptimal routing:
  * In IS-IS, an L1 router sends all traffic to the closest L1/L2 router, even though there could be a shorter path (in terms of metric) if there are multiple L1/L2 routers in the starting area.
  * In OSPF, intra-area routes are always favored over inter-area routes, even when inter-area routes happen to be the shortest. An ABR can advertize the wrong cost to other routers, which results in "area hijacking".

I've come to the conclusion that the only way to properly route flows in a network is to bring the model as close to real-life routing as possible: 
  1. First, Netdim automatically assigns IP addresses and interfaces to all routers.
  2. For each device, a switching / routing table is created to associate a destination address to an exit interface.

![Routing table](https://github.com/mintoo/networks/raw/master/Readme/routing_table.png)

## 3D display

There are 3 layers in NetDim: the physical layer (Ethernet and WDM fiber trunks), the logical layer (routes), and the traffic layer (traffic links).
In order to enhance network visualization, it is possible to have a per-layer view of the network.
Nodes are drawn at all 3 layers, and connected with a dashed line to further improve the display.

![AS Management](https://github.com/mintoo/networks/raw/master/Readme/3D-display.PNG)

## Capacity planning 

Once traffic links are created, they are routed on the trunks. The resulting traffic flow is computed for all for all interfaces. In the following example, the router load-balance the traffic on four equal-cost multi-path.

![Capacity planning](https://github.com/mintoo/networks/raw/master/Readme/capacity_planning.PNG)

## Failure simulation

It is possible to simulate the failure of one or several devices and see how it impacts the network routing and dimensioning. A trunk can be set "in failure" from the right-click menu.
For the failure to be considered, it is required to trigger the update of all routing tables, then route the traffic flows. 
On the same example as above, we see that the router is now load-balancing the traffic on two paths only, and the total traffic flow is computed accordingly.

![Failure simulation](https://github.com/mintoo/networks/raw/master/Readme/failure_simulation.PNG)

## Automatic device configuration

After an AS is created, Netdim shows all Cisco commands required to properly configure the protocol on the device. 
This information can in turn be used along with network simulator like GNS3 to learn how to configure a network.

![Failure simulation](https://github.com/mintoo/networks/raw/master/Readme/config.PNG)

## Transportation problem

The transportation problem consists in finding the best way to carry traffic flows through the network.
It has a number of variations (maximum flow, minimum-cost flow, traffic-demand constrained flow, etc).
Four methods were implemented to solve the transportation problem:

- Ford-Fulkerson algorithm
- Edmond-Karps algorithm
- Dinic algorithm
- Linear programming with GLPK

## Wavelength allocation problem

In an optical-bypass enabled network, a wavelength can cross an optical switch without Optical-Electrical-Optical (OEO) conversion. While this is a step forward towards cheaper and "greener" networks, a trade-off is that there has to be an end-to-end "wavelength continuity": a wavelength stays the same from the source edge to the destination edge, and it cannot be used by different lightpaths on the same optical fiber.

![WA topology](https://github.com/mintoo/networks/raw/master/Readme/WA_problem.png)

In the following example, there are 3 paths. If there is a transponder at "node2" to take care of the wavelength conversion, we need only two wavelengths overall: we can assign a wavelength M to traffic3, N to traffic4, and traffic5 will first use N from node1 to node2, then M from node2 to node3. However, in an optical-bypass enabled network, there can be no OEO conversion at node2: the number of wavelengths we need depends how we assign them.
If we assign M to traffic3 and N to traffic4, we will have to use a third wavelength for traffic5, since M and N are already used. However, we could assign M to both traffic3 and traffic4, which leaves N free to use for traffic5: the minimal number of wavelengths required is 2.

The wavelength allocation problem consists in finding the minimum number of wavelengths that are required, and how to allocate them to lightpaths. This problem can be solved with linear programming.

# A simple use case: create an OSPF tessaract (4-hypercube)

## Create the tessaract

Go to the "Network routing" menu, and select the entry "Graph generation". Click on the "Hypercube" button and leave the dimension to 4.

![Graph creation](https://github.com/mintoo/networks/raw/master/Readme/use_case_step1.PNG)

## Visualize the graph
When the graph is created, all nodes are colocated. Right-click on the canvas, and select the "Drawing > Both" entry. 
Nodes will first be randomly spread accross the canvas, after what the force-directed layout is applied.
You can use the mouse scroll wheel to center the display on the nodes.

![Graph visualization](https://github.com/mintoo/networks/raw/master/Readme/use_case_step2.PNG)

## Create the AS
Select all 4 nodes and right-click on one of them. Choose "OSPF" in the "Type" list, and click on "Create AS". The "Manage AS" panel pops up.

![AS creation](https://github.com/mintoo/networks/raw/master/Readme/use_case_step3.PNG)

## Add trunks to the AS
The AS was created as a set of nodes: it has no trunk yet. Click on the "Find trunks" button.
This will automatically add all trunks which both ends belong the AS.
Add a few edge nodes. Click on the "Create traffic" button: traffic flows will be automatically created between edge nodes.
This AS management panel also display the area topology. In our case, all nodes and trunks are part of the backbone, there is no other area.

![AS management](https://github.com/mintoo/networks/raw/master/Readme/use_case_step4.PNG)

## Assign IP address and look at the configuration panel
Click on "Netdim" logo. This will open a menu where you can choose which action to perform:
- Update AS topology
- Interface allocation: assign Ethernet interfaces to all trunks: these interfaces are used to create the routing table of the attached routers, as well as for the configuration panel.
- IP addressing: assign IP addressing to all interfaces.
- Subnetwork allocation: compute a subnetwork address for all trunks. Subnetworks depend on the IP addresses of both interfaces of the trunk. For example, if the IP addresses are 10.0.0.1/24 and 10.0.0.2/24, the "subnetwork" advertised by the router will be 10.0.0.0/24.
- WC trunk dimensioning: this computes the maximum traffic the trunk may have to carry considering all possible trunk failure. NetDim fails all trunks of the network one by one, and evaluates the impact in terms of bandwidth for each trunk. The highest value is kept in memory, as well as the trunk which failure induces this value.
- Create routing tables.
- Route traffic links: based on the routing tables that were created in the previous step, NetDim finds the path of each traffic flows and map the traffic on physical trunks, just like it's done in real-world networks.
- Refresh labels: update all label values.

In our case, select all actions and confirm.

![Calculate all](https://github.com/mintoo/networks/raw/master/Readme/use_case_step5.PNG)

From this point on, you can:
- Choose which label to display from the "Options" menu (IP address, interface, etc)
- Click on a route to see how the traffic is routed through the AS
- Access the configuration panel by right-clicking on a router, and select the "Configuration" entry.

![Routing](https://github.com/mintoo/networks/raw/master/Readme/use_case_step6.PNG)

## Multi-layer display
Finally, you can trigger the multi-layer display to dissociate traffic links from trunks and better assess the situation.

![Multi-layer display](https://github.com/mintoo/networks/raw/master/Readme/use_case_step7.PNG)