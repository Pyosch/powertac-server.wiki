[_up_](Customer-models)

The current (April 2016) factored-customer model does not handle storage customers, and does not participate directly in balancing. In other words, it cannot generate RegulationCapacity reports to let the balancing market know how much capacity is available. In order to represent thermal storage capacity (heat pumps, cold-storage warehouses, storage water heaters) batteries, and electric vehicles, some enhancements will be needed. Development and implementation of this feature will be tracked by Issue #863. 

## Current structure

Each customer model in the factored-customer world is represented by two structures: a CapacityStructure, and a TariffSubscriberStructure. 