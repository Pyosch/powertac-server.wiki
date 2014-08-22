[_up_](Architecture)

Much of the interesting behavior of the Power TAC simulation comes from its [customer models](Customer-models). Each model represents a population of customers with similar characteristics. Some are low-population bottom-up designs that model individual appliances and people, and some are higher-population top-down statistical models that can represent many thousands of individual customer entities.

A customer model has two basic functions in the simulation:
* Consume and produce energy, and
* Subscribe to tariffs in the tariff market.

Customer models are central to Power TAC, and the ability to add new customer models is an important facet of research value. However, they can be quite complex.
