# Introduction

Netdim is a network design and planning software.

A network in NetDim is made of:
- devices (router, optical switch, host machine or antenna)
- physical links (<a href="https://en.wikipedia.org/wiki/Link_aggregation">trunks</a>)
- routes
- traffic links
- [autonomous systems] (https://en.wikipedia.org/wiki/Autonomous_system_%28Internet%29) (AS)

A physical link in NetDim is called a trunk: it represents a set of physical links aggregated together.
An autonomous system is a set of devices exchanging routing and signalization messages to carry the incoming traffic.
The path of a traffic flow inside an AS depends on the [protocol] (https://en.wikipedia.org/wiki/Communications_protocol) used
in the AS.

# Features

## Graph visualization

The first step to network modelization is graph visualization. One way to visualize a network is to locate all devices on a map. However, this can only be done if we have all GPS coordinates: it is rarely the case. Instead, NetDim relies on graph visualization algorithms to display the network.
Two spring-layout algorithms are implemented: 
- Eades algorithm
- Fructherman-Reingold algorithm

On a 5-layer deep tree which nodes are initially drawn at a random position on the canvas, the algorithm converges within a few seconds to a visually pleasing tree shape.

![Graph visualization](https://github.com/mintoo/networks/raw/master/Readme/visualization.PNG)

## Saving and import/export

Projects can be saved to an excel or a csv format. This can also be used to import an existing network into NetDim.

![Excel project](https://github.com/mintoo/networks/raw/master/Readme/xls_import.PNG)

It is also possible to import graphml files from the [Topology Zoo] (http://www.topology-zoo.org/). The Topology Zoo gathers information about existing networks. All files are provided in the Workspace Folder.
As an example, this is the topology of the BENESTRA network in Slovakia:

![Graphml Impport](https://github.com/mintoo/networks/raw/master/Readme/BenestraBB.PNG)

## AS Management

Nodes and trunks can be added to an AS by selecting them on the canvas, with the right-click menu. The AS topology is displayed in the "AS Management" panel. This window is also used to create and manage areas.
Routes are created between every couple of "edge nodes", in order to prevent the creation of too many routes.

![AS Management](https://github.com/mintoo/networks/raw/master/Readme/AS_management.PNG)

## Routing algorithms

Four algorithms have been implemented to find the shortest path between two devices:
- Dijkstra algorithm
- Bellman-Ford algorithm
- Floyd-Warshall algorithm
- Shortest path with linear programming (GLPK)

Dijkstra algorithm (quasi-linear complexity) is used by default. Variations of Dijkstra algorithm (A*) were implemented to find the traffic path in an AS depending on the protocol.
The reason for using specific algorithms is that multi-area topologies can lead to suboptimal routing:
- In IS-IS, an L1 router sends all traffic to the closest L1/L2 router, even though there could be a shorter path (in terms of metric) if there are multiple L1/L2 routers in the starting area.
- In OSPF, intra-area routes are always favored over inter-area routes, even when inter-area routes happen to be the shortest.

Clicking on a route or a traffic link highlights its path through the network. In both IS-IS and OSPF AS, the aforementioned constraints may cause asymmetrical routing. This is one of the reasons why routes are unidirectional.
Consequently, two routes are created between each pair of edge nodes.

![Route highlight](https://github.com/mintoo/networks/raw/master/Readme/routing.PNG)

## 3D display

There are 3 layers in NetDim: the physical layer (Ethernet and WDM fiber trunks), the logical layer (routes), and the traffic layer (traffic links).
In order to enhance network visualization, it is possible to have a per-layer view of the network.
Nodes are drawn at all 3 layers, and connected with a dashed line to further improve the display.

![AS Management](https://github.com/mintoo/networks/raw/master/Readme/3D-display.PNG)

## Capacity planning

Once traffic links are created, they are routed on the trunks outside an AS, and the routes to cross an AS. The resulting traffic flow is computed for all trunks. This leads to trunk dimensioning and capacity planning.

![Capacity planning](https://github.com/mintoo/networks/raw/master/Readme/capacity_planning.PNG)

## Failure simulation

It is possible to simulate the failure of a device and see how it impacts the network routing and dimensioning.
When highlighting a route's path, the "recovery path" is displayed: it shows how the traffic is being rerouted after the failure has occured.

![Failure simulation](https://github.com/mintoo/networks/raw/master/Readme/failure_simulation.PNG)

## Automatic device configuration

Netdim automatically assigns IP addresses and interfaces to all routers. After an AS is created, Netdim shows all Cisco commands required to properly configure the protocol on the device. 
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

In the following example, there are 3 lightpaths. If there is a transponder at "node2" to take care of the wavelength conversion, we need only two wavelengths overall: we can assign a wavelength l1 to traffic3, l2 to traffic4, and traffic5 will first use l2 from node1 to node2, then l1 from node2 to node3.
However, in an optical-bypass enabled network, there can be no OEO conversion at node2, and we need three wavelengths in total.

The wavelength allocation problem consists in finding the minimum number of wavelengths that are required, and how to allocate them to lightpaths. This problem is solved in NetDim with linear programming.
Create the optical network topology (with WDM trunks and traffic link), then click on "Network routing > RWA".
This will create, in another scenario, a transformed graph, which we use for the LP model.

![WA solution](https://github.com/mintoo/networks/raw/master/Readme/WA_problem2.png)

Go to this new scenario, then click on "Network routing > LP RWA formulation".

# A simple use case: OSPF single-area AS creation and configuration

## Create a full-meshed graph with 4 routers
Click on the ring icon at the bottom of Netdim menu. A window pops up, asking for the number and the type of nodes.
Leave the default parameters and click on "OK".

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
Add a few edge nodes (routes are only created between edge nodes).
This AS management panel also display the area topology. In our case, all nodes and trunks are part of the backbone, there is no other area.

![AS management](https://github.com/mintoo/networks/raw/master/Readme/use_case_step4.PNG)

## Assign IP address and look at the configuration panel
Click on "Netdim" logo. This will trigger the assignment of IP addresses to all routers. It will also create "routes" between each pair of "edge nodes", and compute their path in accordance with the OSPF protocol (since there is only one area, it results in a simple shortest path).
From this point on, you can:
- Choose which label to display from the "Options" menu (IP address, interface, etc)
- Click on a route to see how the traffic is routed through the AS
- Access the configuration panel by right-clicking on a router, and select the "Configuration" entry.
![Routing](https://github.com/mintoo/networks/raw/master/Readme/use_case_step5.PNG)

## Multi-layer display
Finally, you can trigger the multi-layer display to dissociate routes from trunks and better assess the situation.

![Multi-layer display](https://github.com/mintoo/networks/raw/master/Readme/use_case_step6.PNG)
