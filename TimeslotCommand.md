#TimeslotCommand

##Description
TimeslotCommands serve as the basis for time management and are triggered by the Competition Controller. Several actions within the server are started at particular timeslot changes, which are detailed in the user stories below.

Note: Brokers are not limited to acting upon receiving a timeslot event, more specifically, they are not even required to react to timeslot events in any form. Instead they are free to submit their actions any time during competition runtime. However, server response *may* not be immediate but deferred to timeslot events (e.g. a broker can publish a tariff any time he wants but the updated tariff list is only forwarded to customers and brokers upon the subsequent timeslot change while an incoming shout for the wholesale market is processed immediately).  

##Created By: 
- Competition Controller

##Server logic triggered by this command:

###Publish a customer's meter reading of the current timeslot
- CC-Cu-AC-Br: Publishing MeterReadings

[[/figures/TimeslotCommandGenerateMeterReading.png]]

###Calculate Balancing Power for the past timeslot
- CC-AC-DU-AC-Br: Balance MeterReadings

###Publish Tariff List 
- CC-AC-CU-AC-Br: Assign Customer to Tariffs

##Class Diagramm
[[/classDiagrams/TimeslotCommand.png]]
