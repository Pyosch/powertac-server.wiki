	1. API - Customer model to grid
	2. Grid model service within PTAC to pandapower
	
			
	- Script to subdivide the customer models
	- Check Timeslot event: https://github.com/powertac/powertac-server/wiki/Time-management
		○ Check tarif of customers and transfer across api
		○ What is the demand response capacity available? ->  grid model to PTAC
		○ Xml files are an api for the server - broker interaction
			§ Change to direct delivery of data PTAC <-> Grid
		○ Grid within powertac
		○ Exchange information on where the customers are on the grid


Phase 2 - customer demand, gridmodel runs, congestion info comes back
Phase 3 - grid congestions are considered in the balancing market
Phase 4 - changes in the tariff market (only every 6 timeslots)

Genco model provides capacity to the wholesale market
	- Brokers influence the price at the wholesale market
	
Not the brokers responsibility to pay for grid congestion

Tarif transactions stream for the broker
