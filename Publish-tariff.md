[_up_](Scenarios)

For whatever reason, a Broker decides to offer a new Tariff:

1. Broker creates a new TariffSpecification instance, along with the associated Rates. 
1. For any Rates that are not fixed, HourlyCharge instances must be included into the future at least as far as the notification interval.
1. Broker sends serialized TariffSpecification (the serialization process should suck in the Rates and HourlyCharge instances, along with the Broker's ID) to server.
1. Incoming TariffSpecifications are routed to the Accounting service, which creates a Tariff to wrap the TariffSpecification and track its activity (publication date and realized price, for example), and stores both in the database.
1. If the new Tariff contains a list of existing Tariffs that are to be superseded, those Tariffs must be updated with the supersededBy field. This is done by the new Tariff in its init() method.
1. Somehow, the Broker issuing the Tariff is charged a fee for publication of the new Tariff. Presumably this is done by Accounting.
1. New Tariffs are published to all Brokers, by the Accounting Service.
1. Every 6 hours (sim time), Customers look at the available Tariffs (by querying the database) and may decide to switch some of their subscriptions. Note that each Customer (or each individual in a population model) must always have a subscription to some Tariff. This activity can be triggered by posting periodic actions on the TimeService queue, and does not require interaction with the Accounting Service.
1. Subscription and Unsubscription events can lead to credits or debits for the customers. This could be handled in two ways: (1) send a message to the AccountingService for each such event, or (2) just post the credits/debits in the TariffSubscription and wait for the AccountingService to poll all the subscriptions for hourly charges. It most likely has to do this in any case. In either case, the form of a debit/credit needs to be determined. Is it aggregated across a specified number of individual customers, or is there a record for each individual credit/debit. Because there could be large numbers of them, we will assume they are aggregated. In other words, the TariffDoSubscribeCmd and TariffDoUnsubscribeCmd contain a customerCount field.