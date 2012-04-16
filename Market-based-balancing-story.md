[_up_](Development-Roadmap)

The process is described in Section 6 of the spec. We support two balancing schemes, without (Section 6.2.2) and with (Section 6.2.3) controllable capacity. 

## Scenario 1: No controllable capacity
The charges for individual brokers are derived from Equation 15. P+ is the highest price at which energy has traded for the current timeslot, and P- is the lowest. The x_i values are the individual imbalance quantities, positive if the broker's market position is greater than the actual usage of its subscribed customers. The c_0 value is P+ if the DU has to buy power to achieve balance, and P- if the DU must sell power. It is not currently a function of the size of the imbalance.

## Scenario 2: With controllable capacity
With controllable capacity, brokers can submit _balancing orders_ that allow the DU to exercise capacity control in order to achieve balance. Each balancing order specified a tariff, a ratio, and a price, and allows the DU to curtail subscribers to the tariff up to the specified ratio of their actual usage, for the stated price/kwh. Brokers must submit their balancing orders before the customer models run, and the DU runs its balancing process after customer consumption is known for the current timeslot. The DU can determine the actual quantities available for each balancing order by querying `capacityControlService.getCurtailableUsage(order)`. 

Equation 16 is solved through a VCG clearing mechanism. Given a set of balancing orders, the DU:

* Discards the ones that cannot contribute to the solution; if overall balance is negative, then only consumption curtailment is used, and if overall balance is positive, then only production curtailment is used.
* Includes a "dummy" order with essentially infinite capacity that represents procurement or sale of power in the regulating market.
* Sorts the remaining orders by price, with the lowest first. 

Figure 1 shows this situation graphically:

[[figures/balancing-mkt.png|align=center]]

We see here six balancing orders b1-b6, and the dummy order RM. At this point, the current imbalance will fall within the range of one of the orders, in this case b5. All orders with lower prices will be exercised, and b5 will be partially exercised.

The next step is to set prices for each order that is to be exercised. This is done with the VCG mechanism. For each order that is to be exercised, we must discover the price that would have to be paid for its capacity if it were not in the mix. The pricing of order b3 is shown below:

[[figures/balancing-vcg.png|align=center]]

Because the last order exercised (b5 in this case) is in general not completely exercised, we price it by considering it to be two orders, one that is exercised and one that is not, then pricing only the one that is fully exercised. That means, for example, that if we use less than half of the last order, its exercise price will be the same as its order price.

After the pricing is complete, we have the DU cost value needed to solve the quadratic optimization in Equation 15. That value is the actual cost to the DU for the balancing, which is the sum of the costs of the exercised orders.