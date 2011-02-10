[_up_](Architecture)

This page is an index to a set of usage/operational scenarios that should help us clarify and understand exactly how the Server works. Each scenario should describe a single interaction, such as a broker publishing a new Tariff, or a Customer subscribing to a Tariff, etc. Descriptions need to be clear about what initiates the interaction, what types are involved, which messages are sent from where to where, etc.

## Scenarios initiated by the Competition Controller

### [Start of Game](Start-of-Game)

### [End of Game](End-of-Game)

## Scenarios initiated by a Broker

### [Publish Tariff](Publish-Tariff)
A broker can publish a new Tariff at any time.

### [Expire Tariff](Expire-Tariff)
A broker can change the expiration date of an existing Tariff. If the specified date is no later than the current sim time, then no further subscriptions will be allowed, but existing subscriptions will remain valid.

### [Publish new HourlyCharge for existing Tariff/Rate](New-Hourly-Charge)
Brokers with variable-rate Tariffs need to publish an HourlyCharge for each timeslot out to the Rate's notification interval, to cover all timeslots during which that Rate applies.

## Scenarios initiated by a Customer

### [Switch subscription](Switch-Subscription)
A customer can switch some number of its individuals from one Tariff to another. This action may, of course, lead to early-withdrawal penalties and subscription bonuses, an empty subscription (which can presumably be discarded), and a tariff with no remaining subscriptions.

### [Beginning of timeslot](Customer-start-of-timeslot)
At the beginning of each timeslot, each Customer model must retrieve data, run its models, and report results.

## Scenarios initiated by the Accounting Service

### [Gather and execute daily financial transactions](Daily-Financial-Transactions)
Customers who consume power must be billed, and Brokers credited, and Customers who produce power must be paid, and Brokers debited, according to their Tariff agreements.

### [Completion of customer modeling actions](Accounting-start-of-timeslot)
During each timeslot, after Customer models have run their models to determine consumption and production, the Accounting Service must settle the balancing market, run bank transactions, and notify brokers of the results.
