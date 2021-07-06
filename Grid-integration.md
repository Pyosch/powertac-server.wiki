For the co-simulation of Power TAC and the grid, a python-based grid model is integrated into the Power TAC simulation process. The grid model is based on the python API pandapower and a publicly available dataset on distribution grid topologies, also available via an API. The grid model is capable of calculating (optimal) power flows of loads, generators and storages allocated to different nodes. The grid model's interaction with Power TAC is determined by two APIs.

## 1. Interaction of Customer Models and Grid (Customer-Grid Interface)
By this API the customer models are mapped to the grid. The grid model provides information on the size of the grid in terms of the number of nodes as well as the loads, generators and storages currently operated at these nodes. 
The information will be sent from the grid to power TAC via a json-file containing:
* Node ID
* Load/generator/storage at node alongside
  * Max. power
  * Min. power (other than zero)

Whilst the individual models can be allocated and adjusted to different nodes of the grid easily, the existing population models will be subdivided into instances of smaller size in the first place. In other words, we will have several instances or blocks of populations assigned to grid nodes for population models. The split is done in an iterative approach. At first, the existing population models are allocated randomly at different nodes of the grid. Then, a power TAC run is started creating a log file from which the models´ demand and generation time series are withdrawn. The time series are fed into the grid model and a power flow calculation gives an indication of how the population models need to subdivide to fit the grid´s capacity. Knowing the structure of the populations´ demand and supply and the resulting power flow, the population models are split into several instances of smaller size. Once this is done, the new instances are allocated in the grid and power TAC is started again, so the new demand and generation time series can be evaluated. If the resulting demand and generation of all population models have the same order of magnitude as the node they are assigned to, the matching is done. Otherwise, the process has to be repeated until a suitable configuration is found. As a restriction of this approach, each instance´s population size must not be smaller than 50 to 100 to make sure that the statistical performance of the population models is not affected. 
The described approach ensures that the multiple population model instances can act independently from each other and dependent on the node they are assigned to which might result in different preferences in tariffs. The API is defined by a json-file.

## 2. Interaction of Power TAC and Grid Model (Grid Model Interface)
The second API determines the interaction between Power TAC and the grid model and enables bidirectional information exchange. Power TAC sends information on the consumption and production behavior of the customer models for each of the loads, generators and storages at each node back to the grid model. This information is processed by the grid model by calculating the resulting power flow on the physical layer. The information on congestion is then fed into Power TAC again. Again, the information is exchanged back and forth by json files. The API is designed as a domain service that is called by the server information. Thus, there is no direct link between the customer models and the grid model.

### REST API for information exchange between the grid model and Power TAC
The grid model is running on a REST "server", implemented in flask on the Python side. This server needs to be started separately before running simulations with grid considerations. In the standard configuration, it can be accessed via http://127.0.0.1:5000/. This url can be extended with the specific requests mentioned below.

### REST API for information exchange between Power TAC and the grid model
The REST server of the grid model can be addressed via a REST call from the Power TAC side. For this call the Spring RestTemplate is implemented as a Java @Service. Via the @Autowired annotation, this service can be called in different locations of the Power TAC server to interact with the grid model.

### Grid information request
By extending the url of the REST server with ../gridinfo/<grid_element> Power TAC can request the information about the <grid_element>. Elements are for example 'sgen', 'load' and 'storage'. By retrieving this information from the grid model, the information for the adjustments of the customer models in API 1 can be adjusted.

### Version A. 
After the market clearing, power TAC sends a json-file to the grid model containing:
* Node IDs
* Load/generator/storage at node alongside
  * Power value according to market clearing
  * Max. power value depending on available flexibility
  * Min. power value depending on available flexibility
  * List of lists with the cost c between two power values [[p1, p2, c1], [p2, p3, c2], …] ([Additional Information](https://pandapower.readthedocs.io/en/v2.6.0/opf/formulation.html#cost-functions))

Within the grid model, this information is mapped to the corresponding energy resources in the model and an optimal power flow solves the congestions that may appear with the flexibility provided. The resulting power values for each energy resource are sent to power TAC via a json-file. Within power TAC, the provided flexibilities are evaluated and charged accordingly.

#### The process between grid simulation and Power TAC:
**-** After phase 2, net consumption of customers and their flexible capacity are defined in Power TAC.

**-** Brokers offer tariffs with a regulation rate, this rate is what should be paid to subscribed customers for regulation. The price of customers’ flexibility in OPF would be the regulation rate that customers are subscribed to. Knowing available capacity for each customer and the associated price, grid simulation as OPF runs to dispatch the flexibilities in order to relieve the potential congestion. (output: scheduled regulation)

**-** Brokers also offer the same prices for regulation in the balancing market, yet the balancing market is cleared with a VCG auction and the clearing price for each broker might not be the same as what she offers. Therefore, brokers get paid the clearing price and will pay the customer the predefined rate for flexibility. This means that they can profit from the balancing market if the regulation tariff rate is lower than balancing market clearing price. (the quantity of regulation accepted in the balancing market should be subtracted from what is scheduled in grid simulation as *leftover capacity*)

**-** DSO should pay the cost of congestion management (any cost to relieve congestion) to brokers after clearing in the balancing market. Because it is an alternative for grid enhancement. 

**-** At the end of this stage, *leftover capacity* would be scheduled to remove any imbalance.

[[figures/timeslot-timeline-grid.png|width=700px]]

This can be written in a table format as follows:

Messages required to exchange in API 2: grid model interface
| Grid side     | Power TAC side |
| ------------- | -------------  |
| `NodeID`        | `CustomerID`    |
| `CongestionEvents`  | `CustomerInfo`:*Consumption(production)*|
|`CustomerInfo` :  *updated after OPF* |`CustomerFlex`|
| `SchedFlex`:  *OPF schedules flexibility to relieve congestion*  |`CustomFlexPrice`:*price for each flexible resource: regulation rate based on tariff*|

`CustomerFlex`: **Up-reg.** capacity--> EV/battery discharge, DR -
**Down-reg.** capacity--> EV/battery charge

### Version B.
After the market clearing, power TAC sends a json-file to the grid model containing:
* Node IDs
* Load/generator/storage at node alongside
  * Power value according to market clearing

Within the grid model, this information is mapped to the corresponding energy resources in the model and a power flow is run. The grid model then returns a json-file to power TAC containing:
* Node IDs
* Lines alongside
  * Connected node(s)
  * Line Capacity
  * Current power transmitted
* Transformers alongside
  * Connected line(s)
  * Max. power
  * Current power value

Within power TAC the congestions are resolved with the flexibility provided by the energy resources available. The results are sent to the grid model for verification, to start another power flow.

## Co-Simulation

The grid model docks on phase 2 and phase 3 in each timeslot of the simulation process. After the customer models have decided on the amount of consumption and production in phase 2, the production and the demand is mapped and aggregated based on the Customer-Grid Interface. Then, the results are transmitted to the grid model via the grid model interface. Based on these, the grid model calculates the power flow and determines imbalances that will be settled in phase 3.
