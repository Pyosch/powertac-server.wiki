Represents an energy-storage device, the most flexible type of controllable capacity. The ideal storage device is a perfect battery, but many types of imperfect batteries should be representable, as well as thermal-storage devices. The basic difference between a battery and a thermal-storage device is that the thermal-storage device cannot be discharged to obtain electrical power, but its heat is used for some purpose (water or space heating, for example). It can store energy by increasing its temperature, and can "deliver" energy by allowing its temperature to fall.

### Parameters
Some parameters apply to the device (or a population of devices) and some to the intersection of devices and tariffs. This implies that population models must be subdivided by tariff, and the subdivisions will change when customers change tariffs.

* Capacity (kwh)
* Charge level (kwh, by tariff) - current status
* Max charge rate (kw)
* Default charge rate (kw)
* Max discharge rate (kw)
* Internal discharge rate (kw) - this is zero for an ideal battery

### Operation
Up-regulation can be accomplished by reducing the charge rate, or by discharging if the max discharge rate is greater than zero. Charge rate can be below the internal discharge rate as long as charge level > 0.

Down-regulation can be accomplished by increasing the charge rate as long as charge level < capacity.

### Vehicle batteries and other disconnectable storage devices.
When a vehicle is attached, it may have a non-zero charge level. The need to re-charge the battery to a given level at a given time can be modeled by manipulating the internal discharge rate and the visible allowable charge rate, and managing the capacity and charge level to represent the portion of stored energy that is available for external control (balancing or economic controls).

### Tariff representation
Lots of questions to be resolved:
* Is a battery a PowerType?
* If it is a Storage type, then is a water heater also a storage device?
* Are there controllable capacities that are not storage devices?