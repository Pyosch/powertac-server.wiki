A customer model for the Power TAC simulator must provide several capabilities:
* Initialize, with properties set by a configuration file.
* Simulate the model elements in each timestep.
* Record state transitions in the state log file.
* Record significant events in the trace log file.
* Evaluate and subscribe to tariffs.
* Save model state to the bootstrap record, and reload state at the start of a sim session.