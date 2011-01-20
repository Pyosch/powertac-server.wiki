## General competition timeline 

The timeline is represented by timeslots of an equal duration 

[[figures/timehorizon.png|width=700px]]

*Please explain the difference between an enabled and a disabled timeslot.*

## Tariff events and constraints

[[figures/tariffTimeline.png|width=700px]]

###Publishing tariff offers
Brokers can send tariffs to the server until 24 hours prior to the possible start date of the tariff.

###Sending tariffList to Customers
Published tariffs are stored by the accounting service. Each day at a specified time t (0:00) the accounting service sends a tariffList to the customers. The tariffList comprises all tariffs that will be available for the day starting at t+1d. 

###Customer subscription and negotiation
After receiving the tariffList customers can subscribe or negotiate a particular tariff available in the tariffList within the following 24hours.
The subscription duration has to be one day or a multiple of a day. Intraday tariffs are therefore currently not possible.

###Publishing contracts
If a customer decides to subscribe a particular tariff the respective broker is informed with the beginning of the contract. (24 hours after the submission deadline for the tariff.)