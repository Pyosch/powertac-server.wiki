Represents an energy-storage device, the most flexible type of controllable capacity. The ideal storage device is a perfect battery, but many types of imperfect batteries should be representable, as well as thermal-storage devices. The basic difference between a battery and a thermal-storage device is that the thermal-storage device cannot be discharged to obtain electrical power, but its heat is used for some purpose (water or space heating, for example). It can store energy by increasing its temperature, and can "deliver" energy by allowing its temperature to fall.

### Parameters
Some parameters apply to the device (or a population of devices) and some to the intersection of devices and tariffs. This implies that population models must be subdivided by tariff, and the subdivisions will change when customers change tariffs.

* Capacity (kwh)
* Charge level (kwh, by tariff) - current status
* Max charge rate (kw)
* Default charge rate (kw)
* Max discharge rate (kw)
* Internal discharge rate (kw) - this is zero for an ideal battery


### Specific Parameters for Electric Vehicles
* Charging Availability
* Discharging Availability
* Capacity Available apart from driving
* Capacity need from driving needs in a 24h horizon


### Operation
Up-regulation can be accomplished by reducing the charge rate, or by discharging if the max discharge rate is greater than zero. Charge rate can be below the internal discharge rate as long as charge level > 0.

Down-regulation can be accomplished by increasing the charge rate as long as charge level < capacity.

### Vehicle batteries and other disconnectable storage devices.
When a vehicle is attached, it may have a non-zero charge level. The need to re-charge the battery to a given level at a given time can be modeled by manipulating the internal discharge rate and the visible allowable charge rate, and managing the capacity and charge level to represent the portion of stored energy that is available for external control (balancing or economic controls).

Charging Availability represents the time intervals that the EV is close to a plug and needs to charge the battery. The battery can be charged up to the max charge rate or less, depending on the duration of the charging availability and the particular driving needs of the customer. Typically customers can charge when they are at home or at work.

Discharging Availability represents the time intervals that the EV is close to a plug for discharging power back to the grid. The max discharge rate is determined by the max Capacity needed for driving, the Discharging Availability duration and mostly occurs when the customer - EV owner is at home. He may need to discharge part of his battery to offset household consumption during peak hours.

The model evaluates the tariffs using the logit model used for the population models, for various rationality rates.

### Tariff representation
Lots of questions to be resolved:
* Is a battery a PowerType? Or is it just a consumption device with a curtailment capacity > 1?
* If it is a Storage type, then is a water heater also a storage device?
* Are there controllable capacities that are not storage devices?
* How do we specify curtailment for a storage device, when it could be either production curtailment or consumption curtailment? Do we just allow negative values? Do we have to specify a range?
* How do we specify tiered rates for storage devices? Are there separate production and consumption tiers?
* Is an EV just a consumption device with a high curtailment factor? If so, then perhaps a solar array with an attached battery is a production device with a high curtailment factor.

### Proposal 1: Batteries are a kind of consumption
Could we use consumption tariffs for batteries? A non-ideal battery loses some energy on every charge cycle, so the net power flow long-term is into the battery. Electric vehicles use most of the battery capacity for driving. 

So one way to think about a storage tariff (including thermal storage) is to assume that there is a certain amount of power usage.