[_up_](Scenarios)<br/>
When a Broker offers a Tariff (by sending a TariffSpecification), it may specify an expiration date. This is the date beyond which no further subscriptions are allowed. Customers are not automatically unsubscribed, however. They may retain their subscriptions as long as they like, unless the Broker wishes to completely withdraw (or "revoke") the Tariff. 

A Broker may change the expiration date on an existing Tariff by sending a `TariffExpire` message. It may revoke a Tariff by sending a `TariffRevoke` message.

## Changing expiration date
The expiration date on a Tariff may be changed to any date that is not in the past. This has the effect of preventing further subscriptions on or beyond that date, except that it will not prevent new subscriptions during the timeslot when the message arrives at the server.

The new expiration date may be sooner or later than the current expiration date for the Tariff. It may even be used to re-activate an existing, expired Tariff.

When the `TariffExpire` message arrives at the server, it is routed to the Tariff Market Service, which 

* looks up the Tariff specified in the command
* validates the command by ensuring that the Tariff exists and belongs to the Broker who sent the message, and
* passes it to the Tariff's expire() method. 

Once a Tariff's expiration date has arrived, it will fail to process further subscription attempts by returning a null from the subscribe() method.

## Revoking a Tariff
If a Tariff is revoked, then all existing subscriptions will be switched to different Tariffs at the end of the current timeslot, after all billing activity has completed. The rules are:

* If the revoked Tariff has already been superseded by some other Tariff (from the same Broker), then the customer's subscription is switched to the superseding Tariff, with a contract-expiration date on the current day (so the customer may drop the subscription without penalty).
* If the revoked Tariff has not been superseded, then the customer's subscription is switched to the original default Tariff from the default Broker.

The revoke operation does not occur while Customers are evaluating Tariffs. This is accomplished by having the Tariff Market Service process the revoke commands after all Customers have finished their daily activities.