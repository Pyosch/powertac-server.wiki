For the co-simulation of Power TAC and the grid, a python-based grid model is integrated into the Power TAC simulation process. The grid model is based on the python API pandapower and a publicly available dataset on distribution grid topologies, also available via an API. The grid model is capable of calculating (optimal) power flows of loads, generators and storages allocated to different nodes. The grid model's interaction with Power TAC is determined by two APIs.

## 1. Interaction of Customer Models and Grid (Customer-Grid Interface)
By this API the customer models are mapped to the grid. The grid model provides information on the size of the grid in terms of the number of nodes as well as the loads, generators and storages currently operated at these nodes. 
The information will be sent from the grid to power TAC via a json-file containing:
* Node ID
* Load/generator/storage at node alongside
  * Max. power
  * Min. power (other than zero)

Whilst the individual models can be allocated and adjusted to different nodes of the grid easily, the population models will be allocated based on bundles to different sections of the grid. In other words, we will have blocks of populations assigned to grid nodes for population models. Population blocks in different grid nodes may have conflict of preference in tariffs that should be addressed during API development. By this, it is ensured that the statistical performance of the population models is not affected. The API is defined by a json-file.


## 2. Interaction of Power TAC and Grid Model (Grid Model Interface)
The second API determines the interaction between the simulation in Power TAC and the grid model and enables bidirectional information exchange. Power TAC sends information on the consumption and production behavior of the customer models for each of the loads, generators and storages at each node back to the grid model. This information is processed by the grid model by calculating the resulting power flow on the physical layer. The information on congestion is then fed into Power TAC again. Again, the information is exchanged back and forth by json files. The API is designed as a domain service that is called by the server information. Thus, there is no direct link between the customer models and the grid model.

### Version A. 
After the market clearing, power TAC sends a json-file to the grid model containing:
* Node IDs
* Load/generator/storage at node alongside
  * Power value according to market clearing
  * Max. power value depending on available flexibility
  * Min. power value depending on available flexibility
  * List of lists with the cost c between two power values [[p1, p2, c1], [p2, p3, c2], …] ([Additional Information](https://pandapower.readthedocs.io/en/v2.6.0/opf/formulation.html#cost-functions))

Within the grid model, this information is mapped to the corresponding energy resources in the model and an optimal power flow solves the congestions that may appear with the flexibility provided. The resulting power values for each energy resource are sent to power TAC via a json-file. Within power TAC, the provided flexibilities are evaluated and charged accordingly.

#### The back an forth process at each time slot between grid simulation and Power TAC:
After phase 2, net consumption of customers and their flexible capacity are defined in Power TAC.

1- Brokers offer tariffs with a regulation rate, this rate is what should be paid to subscribed customers for regulation. The price of customers’ flexibility in OPF would be the regulation rate that customers are subscribed to. Knowing available capacity for each customer and the associated price, grid simulation as OPF runs to dispatch the flexibilities in order to relieve the potential congestion. (output: scheduled regulation)

2- Brokers also offer the same prices for regulation in the balancing market, yet the balancing market is cleared with a VCG auction and the clearing price for each broker might not be the same as what she offers. Therefore, brokers get paid the clearing price and will pay the customer the predefined rate for flexibility. This means that they can profit from the balancing market if the regulation tariff rate is lower than balancing market clearing price. (Question: the quantity of regulation accepted in the balancing market should be subtracted from what is scheduled in grid simulation as leftover capacity?)

3- DSO should pay the cost of congestion management (any cost to relieve congestion) to brokers after clearing in the balancing market. Because it is an alternative for grid enhancement. 

4- At the end of this stage, leftover capacity would be scheduled to remove any imbalance.


This can be written in a table format as follows:

Messages required to exchange in API 2: grid model interface
| Grid side     | Power TAC side |
| ------------- | -------------  |
| `NodeID`        | `CustomerID`    |
| `CongestionEvents`  | `CustomerInfo`:*Consumption/production*|
|`CustomerInfo` :  *updated after OPF* |`CustomerFlex`|
| `SchedFlex`:  *OPF decides to use to relieve congestion*  |`CustomFlexPrice`:*price for each flexible resource: regulation rate based on tariff*|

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


[[figures/timeslot-timeline-new.png|width=700px]]




## Notes

Not the brokers responsibility to pay for grid congestion

Tarif transactions stream for the broker

## Step 1: Check the API within Power TAC
Genco model provides capacity to the wholesale market
	- Brokers influence the price at the wholesale market

- Script to subdivide the customer models

- checkout messages for brokers (**broker proxy service**; server main)
   - implement the json message between PTAC and the grid as well as the changes within PTAC

## Step 2: Check the API between Power TAC and the grid model
* Which libraries are we using?
* Which data format (json)?
* what should the messages between Power TAC and the grid model look like?
* Check Timeslot event: https://github.com/powertac/powertac-server/wiki/Time-management
* Check tariff of customers and transfer across api
* What is the demand response capacity available? ->  grid model to PTAC
* Xml files are an api for the server - broker interaction
* Change to direct delivery of data PTAC <-> Grid
* Grid information within powertac
* Exchange information on where the customers are on the grid
* Phase 2 - customer demand, grid model runs, congestion info comes back
* Phase 3 - grid congestions are considered in the balancing market
* Phase 4 - changes in the tariff market (only every 6 timeslots)

1. API - Customer model to grid
2. Grid model service within PTAC to pandapower

## Step 3
