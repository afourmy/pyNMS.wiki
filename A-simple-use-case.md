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