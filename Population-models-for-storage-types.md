[_up_](Customer-models)

The current (April 2016) factored-customer model does not handle storage customers, and does not participate directly in balancing. In other words, it cannot generate RegulationCapacity reports to let the balancing market know how much capacity is available. In order to represent thermal storage capacity (heat pumps, cold-storage warehouses, storage water heaters) batteries, and electric vehicles, some enhancements will be needed. Development and implementation of this feature will be tracked by Issue #863. 

## Current structure
Each customer model in the factored-customer world is represented by two structures: a CapacityStructure, and a TariffSubscriberStructure. 

### CapacityStructure
Contains the configuration elements for some capacity type. This drives consumption behavior, and describes what will happen in the case of a curtailment. It does not contain the information needed to compute regulation capacity, and the shifting behavior is probably not sufficiently detailed to support an electric vehicle population.

### TariffSubscriberStructure
