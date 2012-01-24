[_up_](Architecture)

## Definition
Controllable capacity can represent production or consumption, and can behave on a spectrum from fully-discretionary to fully-shiftable. Customers may choose tariffs specifically designed for controllable capacities, or they may choose more general tariffs that do not provide for control.

* **Discretionary capacity** is energy that can be used or produced if available/needed, otherwise not. A common example is a heat pump with a gas furnace as a backup. Another example might be a water pump that could be run using an electric motor or a diesel engine (or perhaps a windmill).
* **Shiftable capacity** is capacity that can be shifted to a later timeslot, but total energy use over some time horizon is a function of customer needs and activities (and possibly weather). Batteries, either installed primarily for energy storage or as part of an electric vehicle, are shiftable, because they must be re-charged after being discharged. A solar array with auxiliary battery storage is an example of shiftable production capacity.

Many shiftable capacities are at least partially discretionary, since a water heater uses less energy overall if the temperature of the water drops, both because less heat is lost through insulation, or because at least some of the water it delivers is at a lower temperature (although in many cases more is used to compensate). In the real world, shiftable capacities also vary in the time interval over which the shifted capacity is re-introduced, and in the maximum interruption interval.

## Roles
Three roles interact in order to expose, operate, evaluate, and control controllable capacities: Customers, Brokers, and the Distribution Utility.

### Customers
have loads and sources that may be controllable, and they have preferences over convenience and energy prices that will affect their evaluations of tariff offerings that propose to exercise controls.

Within each customer model, each type of power capacity that might _ever_ be subscribed to a separate tariff must be separately metered and reported. Therefore, a household customer with an interruptible water heater will have two meters and must essentially behave as two customers, even when both are subscribed to the same tariff, although those two "virtual" customers may of course share other properties, such as preferences. This means that such a customer will always produce two TariffTransactions for energy usage in each timeslot.

### Brokers
Brokers are motivated to offer tariffs for interruptible capacity for two reasons:

* to avoid balancing charges, a broker may authorize the DU to exercise controls just in case doing so would be beneficial to the broker. Such controls are called _balancing controls_.
* to reduce wholesale power costs, a broker may request the DU to exercise controls for a specific timeslot. These controls are called _cost controls_.

Of course, brokers must also factor in the future cost of customer inconvenience resulting from service interruptions. 

###The Distribution Utility
The Distribution Utility is responsible for actually exercising capacity controls, because it controls the physical infrastructure. In each timeslot, it must exercise cost controls _before_ the customer models run for that timeslot, and balancing controls _after_ the customer models run. This means that the result of operating the controls must be communicated not only to the brokers, but also back to the customers, which in turn will need to issue additional tariff transactions for each affected tariff subscription, to correct for over or under-reporting in the original transactions.

## Representation

## Tariffs
