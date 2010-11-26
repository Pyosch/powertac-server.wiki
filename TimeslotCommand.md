#TimeslotCommand

##Description
TimeslotCommands serve as the basis for time management and are triggered by the Competition Controller. Several actions within the server are started at particular timeslot changes, which are detailed in the user stories below.

Additional information is found under [[Time Management]].

Note: Brokers are not limited to acting upon receiving a timeslot event, more specifically, they are not even required to react to timeslot events in any form. Instead they are free to submit their actions any time during competition runtime. However, server response *may* not be immediate but deferred to timeslot events (e.g. a broker can publish a tariff any time he wants but the updated tariff list is only forwarded to customers and brokers upon the subsequent timeslot change while an incoming shout for the wholesale market is processed immediately).

##Created By: 
- Competition Controller

##Server logic triggered by this command:

###Publish a customer's meter reading of the current timeslot
- CC-Cu-AC-Br: Publishing MeterReadings

A TimeslotCommand for a *current* timeslot triggers the customer service activator generateMeterreading(), which determines the customer's power consumption / generation for this timeslot which is subsequently sent as a MeterReadingCommand to both the customer's broker and the accounting service. This command triggers the accounting service to log the consumption of this customer in this timeslot.

[[/figures/TimeslotCommandGenerateMeterReading.png]]

###Calculate Balancing Power for the past timeslot
- CC-AC-DU-AC-Br: Balance MeterReadings

[[/figures/TimeslotCommandCalculateBalancingPower.png]]

###Publish Tariff List 
- CC-AC-CU-AC-Br: Assign Customer to Tariffs

[[/figures/TimeslotCommandPublishTariffList.png]]

###Time proceed
- CC-BR: Brokers are informed about timeslot change

###Calculate Timeslot Emission Tax / Renewable Subsidy
- CC-AC-TA-AC-BR

##Class Diagramm
[[/classDiagrams/TimeslotCommand.png]]