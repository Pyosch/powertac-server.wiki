[_up_](Architecture)

Much of the interesting behavior of the Power TAC simulation comes from its [customer models](Customer-models). Each model represents a population of customers with similar characteristics. Some are low-population bottom-up designs that model individual appliances and people, and some are higher-population top-down statistical models that can represent many thousands of individual customer entities.

A customer model has two basic functions in the simulation:
* Consume and produce energy, as determined by the current model state, the current tariff, and the weather; and
* Subscribe to tariffs in the tariff market.

Customer models are central to Power TAC, and the ability to add new customer models is an important facet of research value. However, they can be quite complex. Here are some goals for a new customer-model architecture:
* Use the standard configuration scheme, to allow configuration in a binary environment. Currently, configuration for most models is uses files in src/main/resources. This may require some updates to the current configuration scheme.
* As far as possible, separate tariff-evaluation from energy consumption/production. This is already mostly done through the use of tariff evaluators.
* Although all existing customer models (as of August 2014) are internal to the simulation server, it would be desirable to allow for external customer models, to allow Power TAC to make use of existing behavioral models.

As a starting point, we'll look at the customer-models module in release 1.1.0. It contains a set of cold-storage warehouses that can be managed for energy storage. Individual models are subclasses of AbstractCustomer, which supports tariff evaluation and access to services (repositories). The AbstractCustomer in server-interface is similar, but contains quite a bit of dead code.