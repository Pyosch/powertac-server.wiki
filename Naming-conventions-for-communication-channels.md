## Channel names
To keep channel names as readable as possible we want to stick to the following channel naming convention:

**$Source$Destination$Command**Channel

Where $Source is the name of the channel source, e.g. Accounting service, $Destination is the destination name, e.g. a broker, and $Command is the command name of this channel.

##Command names
Commands are named as follows:

**$ObjectCommand$CommandType**

Where $ObjectCommand is the Object of this command, e.g. TariffCommand, ShoutCommand, TimeSlotCommand

and $CommandType is the type of the command, e.g. Publish, Revoke, Update

##[[Discussion|http://power-tac-developers.975333.n3.nabble.com/Comment-on-Naming-Conventions-for-Communication-Channels-td2054251.html]]