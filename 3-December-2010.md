After a presentation of the new server structure and the technical foundations by David we proceeded to a lively discussions of our tariff model. The key conflict which arose is (as often) richness vs. tractability. The current attributes list in the wiki was compiled from what is out there (mainly English market) not from a customer modelling perspective. Since besides a realistic desciption of the power market consumer modelling as well as a robust game design are a key goals of our project we spent some time to elaborate on what aspects are ultimately required for our initial launch.

Key results and decisions:

* OWL ontology is powerful and enables queries against tariff base: “Customer wants a tariff which is better in two dimensions than my current”
 ** However, reasoning can create a lot of overhead in the game context as we need F-logic triples (problem also showed up in SESAM project)
 ** Technology-wise simple XML objects are preferred – just parse them as java objects on the server which could be hard
 ** **Solution**: The OWL tariff ontology will be kept as a full specification but in every given year we focus on specific type of tariff detail and elaborate on these effects with a simpler representations

* Bundling of multiple customer attributes (e.g. solar panel + family power plan + electriv vehicle with V2G), although being an important concept in marketing and pricing, may be a bit too complex for our first realization:
* We will proceed by modelling these in a seperate fashion, i.e. a solar panel customer, a family power customer and an EV with V2G customer which will each sign up for a separate contactl. This allows easier customer models and allows brokers to easily understand what tariff properties attract what type of customer
* Potentially, we find a nice workaround which facilitates both aspects from bundling and this more separate approach

* Entry/ exit fees are a good way to capture customer inertia and very common in the marketplace (cell phone contracts) - should be kept
* Two tier and multi-tier pricing potentially too complex


** There was a discussion on the amount of tariff traffic data communication. John asks to keep this in mind. Unclear if the traffic limitation due to competition controller is enough - will need to check this as soon as we have a running system.

•	Customer needs to process tariffs every five seconds – Carsten: it could but does not have to
•	Object graphs should be preferred as current tariffs
•	Tariff properties required not found yet:
o	Interruptable consumption
o	Solar, Wind attributes included in tariff but no value set
o	Storage yes / no (Battery, EV, Thermal storage)
o	Balancing capacity available
o	These are all different kinds of behaviors that brokers need to evaluate risk.
o	Type of customer
o	(Power set) problems – customer with solar, customer with battery, customer with solar/battery, customer with neither are 4 roles in discriminator scheme but the same in John’s
o	Concerned about poveraged model
o	No broker is interested a base of customers who do not have balancing capability
o	All tariffs should be attractive to everybody
o	John’s approach: Publish tariffs that are “eierlegende Wollmilchsäue” and everybody picks what he likes out there the rest of the tariff is ignored
o	Bundling tariff possible or not? [Most people with solar panel want to consume from this]
o	Worried that we create a model that is poorly explaining reality, and thus 
o	As a Broker offering lower price for consumption depending on capability of the customer e.g. Storage offered.
o	Difference between Population and individual Customer model
o	How does the metering work when you have multiple tariffs
o	Single household has e.g. 3 customertypes for consumption, storage and generation separately
o	Still behaviour that cannot be represented but can be done later
Carsten:
•	
•	
Thomas reminds about the problems of finding customer preference models with ever more complex tariffs.
Arbitrary Tariffs ok, but needs to be specified to cut down the complexity
Simple Modell without complexity issues.
