[_up_](Scenarios)<br/>
At the beginning of each timeslot, the competition controller will be activated by the clock, presumably because it has put its activation closure on the clock queue. During the timeslot, the competition-controller activates other server components in three phases, as shown below:
![Competition controller timeslot process](classDiagrams/cc-timeslot-seq.png)

In each of the three phases, the order of calls is not important; in fact, they can be run in parallel threads. These dependencies could clearly be inverted through an observer-type interaction.