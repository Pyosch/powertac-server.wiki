#TimeslotCommand

##Description
TimeslotCommands serve as the basis for time management and are triggered by the Competition Controller. Actions within the server are started at particular timeslot changes.

##User Stories
- CC-Cu-AC-Br: Publishing MeterReading
- CC-AC-DU-AC-Br: Balance MeterReadings
- CC-AC-CU-AC-Br: Assign Customer to Tariffs

##Class Diagramm
id:Long \newline
startDate:YodaDate.LocalDateTime

startDate:YodaDate.LocalDateTime
isCurrent:Boolean