[_up_](Scenarios)

1. Broker creates a new HourlyCharge instance for a variable Rate r on some Tariff t.
1. Broker sends new HourlyCharge to the server
1. Accounting service receives message, looks up Tariff t, and passes message content to t.addHourlyCharge() method.
1. Tariff inspects HourlyCharge to extract Rate ID, looks up Rate, passes HourlyCharge instance to r.addHourlyCharge().

<strong>Open question:</strong> Do HourlyCharge notifications get sent to all the Brokers? As individual messages, or bundled?<br/>
<strong>Open question:</strong> Do Customers need to be notified of these updates, or do they autonomously inspect the current and future values for variable rates in the process of running their models. For now, we assume that they inspect the rates, and no notifications are necessary.