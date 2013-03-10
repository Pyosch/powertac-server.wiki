Represents an energy-storage device with some ability to remotely control charging and/or discharging. This is the most flexible type of controllable capacity. The ideal storage device is a perfect battery, but many types of imperfect batteries should be representable, as well as thermal-storage devices. The basic difference between a battery and a thermal-storage device is that the thermal-storage device cannot be discharged to obtain electrical power, but its heat is used for some purpose (water or space heating, for example). It can store energy by increasing its temperature, and can "deliver" energy by allowing its temperature to fall.

Storage can be a property of either a consumption device (like a water heater or an electric vehicle), or of a production device (like a solar array with a backup battery). Storage devices 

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

The lowest State of Charge (SOC) for the battery is 20%. Lower than this percentage destroys the battery's lifetime.

### Tariff representation
Lots of questions to be resolved:
* Is a battery a PowerType? Or is it just a consumption device with a curtailment capacity > 1?
* If it is a Storage type, then is a water heater also a storage device?
* Are there controllable capacities that are not storage devices?
* How do we specify curtailment for a storage device, when it could be either production curtailment or consumption curtailment? Do we just allow negative values? Do we have to specify a range?
* How do we specify tiered rates for storage devices? Are there separate production and consumption tiers?
* Is an EV just a consumption device with a high curtailment factor? If so, then perhaps a solar array with an attached battery is a production device with a high curtailment factor.

### Real World Tariff Examples
1. **On peak** rate: $ 0.18195 per KWh (9 am-11pm) Mon.-Fri. **Off peak** rate: $ 0.07695 per KWh (11pm-9 am) Mon.-Fri. & All day Sat., Sun.
2. $40 a month per vehicle (Limited to 250 customers)
3. **Summer**: July 1- September 30, 10 p.m. to 6 a.m. 	$ 0.05648 kWh. **Winter**: October 1 - June 30, 10 p.m. to 6 a.m.
4. **Off peak** rate: $ 0.16 per KWh (5 am-12pm & 6pm- 12am).  **On peak** rate: $ 0.26 per KWh (12pm-6 pm). **Super Off peak** $ 0.14 per KWh (12am-6 am)


### Proposal 1: Batteries are a kind of consumption
Could we use consumption tariffs for batteries? A non-ideal battery loses some energy on every charge cycle, so the net power flow long-term is into the battery. Electric vehicles use most of the battery capacity for driving. 

We already have the curtailment mechanism to allow the broker (or the DU) to exercise remote control. So far, we have treated curtailment as a fraction 0 <= _c_ <= 1. If _c_ = 0, then remote control is not supported. Otherwise, it's the proportion of power that would have been used in the current timeslot that can be moved to the following timeslot. Standard off-peak programs typically have _c_ = 1; they can turn off your power for several hours.

One way to think about a storage tariff (including thermal storage) is to assume that there is a certain amount of power usage on some schedule determined by the model, and that curtailment can be positive or negative. In other words, -1 <= _c_ <= 1; with _c_ = -1, the battery is charging at the maximum rate, until it's full. With _c_ = 1, it's discharging at the maximum rate, until it's empty. This would also work for a thermal storage device -- a negative curtailment would pour energy into the device, raising (for a heater) or lowering (for a refrigerator) its temperature, within the temperature range set by the model. The difference is that you cannot get electrical energy back out of a thermal storage device, you have to wait until the thermal energy is used by whatever process it's connected to (someone runs a dishwasher, for example). So a positive curtailment does not get energy out, it just reduces consumption.

The exact definition of curtailment is in the CapacityControl, TariffSubscription, and Customer model. Their interactions to support economic and balancing control are [fairly well documented](Capacity-control).

The final issue (for now) is how the customer pays for power and what benefits are provided for allowing external control. Currently, the model is that customers get a discount on the consumption rate in exchange for permitting curtailment. This scheme does not seem appropriate for a battery, or for negative curtailments. One possibility is to simply use periodic payments - just pay the customer by the month for the privilege of using curtailment. Another would be to pay for negative curtailments by the kwh. The fixed payment approach is probably not practical for EVs if customers want to control how much curtailment is used. It might also be possible to compute a discount as a ratio of negative curtailments to actual usage. Are there any real-world models for this?