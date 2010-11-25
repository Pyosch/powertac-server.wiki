#Command Objects

Command Objects represent the payload of messages sent between the broker agents and the server or within the server.
External to internal command objects specify the possible actions of the brokers. Information sent to the brokers can be separated by public and by individual information.  

## External to internal
[[https://github.com/powertac/server/wiki/ExternalToInternalCommands.png|width=800px]]

* [[PublishTariffCommand]]
* [[RevokeTariffCommand]]
* [[UpdateTariffCommand]]
* [[SubmitShoutCommand]]
* [[DeleteShoutCommand]]
* [[EditShoutCommand]]

## Internal to external individual
[[https://github.com/powertac/server/wiki/InternalSelectedExternalCommands.png]]

* [[TariffReplyCommand]]
* [[CustomerInfoCommand]]
* [[MeterReadingCommand]]
* [[DepotPositionCommand]]
* [[CashPositionCommand]][[/path/to/image.png]]

## Internal to public
[[https://github.com/powertac/server/wiki/InternalAllCommands.png]]

* [[CompetitionStatusCommand]]
* [[TimeslotStatusCommand]]
* [[WeatherDataCommand]]
* [[TariffListCommand]]
* [[CustomerInfoCommand]]

## Internal to internal
* [[MRSumCommand]]
