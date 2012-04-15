[_up_](Development-Roadmap)

The process is described in Section 6 of the spec. We support two balancing schemes, without (Section 6.2.2) and with (Section 6.2.3) controllable capacity. 

## Scenario 1: No controllable capacity
The charges for individual brokers are derived from Equation 15. P+ is the highest price at which energy has traded for the current timeslot, and P- is the lowest. The x_i values are the individual imbalance quantities, positive if the broker's market position is greater than the actual usage of its subscribed customers. The c_0 value is P+ if the DU has to buy power to achieve balance, and P- if the DU must sell power. It is not currently a function of the size of the imbalance.

## Scenario 2: With controllable capacity
With controllable capacity, brokers can submit _balancing orders_ that allow the DU to exercise capacity control in order to achieve balance. Each balancing order specified a tariff, a ratio, and a price, and allows the DU to curtail subscribers to the tariff up to the specified ratio of their actual usage, for the stated price/kwh. Brokers must submit their balancing orders before the customer models run, and the DU runs its balancing process after customer consumption is known for the current timeslot. The DU can determine the actual quantities available for each balancing order by querying `capacityControlService.getCurtailableUsage(order)`. 

Equation 16 is solved through a VCG clearing mechanism. Given a set of balancing orders, the DU:

* Discards the ones that cannot contribute to the solution; if overall balance is negative, then only consumption curtailment is used, and if overall balance is positive, then only production curtailment is used.
* Includes a "dummy" order with essentially infinite capacity that represents procurement or sale of power in the regulating market.
* Sorts the remaining orders by price, with the lowest first. Figure 1 shows this situation graphically:

[[figures/balancing-mkt.png|alt=balancing market|align=center|width=800]]