There appear to be two alternative mechanisms for running this process:
<ul>
<li>Accounting Service polls Customers, or perhaps Tariffs (and the DU) for transactions. This need not make Accounting dependent on Tariffs and DU if the polling works with callbacks -- Tariffs and DU register callbacks with Accounting Service, and AS just calls all of them during each timeslot, expecting a Transaction instance to be returned that can be recorded in the log and executed to update accounts.</li>
<li>Tariff Subscriptions (or perhaps Customers) and DU autonomously compute charges daily and send them to the Accounting Service.</li>
</ul>