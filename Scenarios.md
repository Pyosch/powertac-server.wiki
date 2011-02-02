[_up_](Architecture)

This page is an index to a set of usage/operational scenarios that should help us clarify and understand exactly how the Server works. Each scenario should describe a single interaction, such as a broker publishing a new Tariff, or a Customer subscribing to a Tariff, etc. Descriptions need to be clear about what initiates the interaction, what types are involved, which messages are sent from where to where, etc.

## [Publish Tariff](Publish-Tariff)
A broker can publish a new Tariff at any time.

## [Expire Tariff](Expire-Tariff)
A broker can change the expiration date of an existing Tariff. If the specified date is no later than the current sim time, then no further subscriptions will be allowed, but existing subscriptions will remain valid.

## [Publish new HourlyCharge for existing Tariff/Rate](New-Hourly-Charge)
Brokers with variable-rate Tariffs need to publish an HourlyCharge for each timeslot out to the Rate's notification interval, to cover all timeslots during which that Rate applies.