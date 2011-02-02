[_up_](Scenarios)

For whatever reason, a Broker decides to offer a new Tariff:

1. Broker, using the org.powertac.common.TariffBuilder service (in the Broker process), creates a new Tariff instance, along with the associated Rates. 
1. For any Rates that are not fixed, HourlyCharge instances must be included into the future at least as far as the notification interval.
1. Broker sends serialized Tariff (the serialization process should suck in the Rates and HourlyCharge instances, but somehow we need to make sure it serializes the Broker's ID and not the Broker itself.
1. Incoming Tariffs are routed to the Accounting service, which stores them in the database. Does it do anything else with them?
1. Every 6 hours (sim time), Customers look at the available Tariffs and may decide to switch subscriptions. Note that each Customer (or each individual in a population model) must always have a subscription to some Tariff. This activity can be triggered by posting periodic actions on the TimeService queue.