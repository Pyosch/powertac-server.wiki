## What is an experiment?
An experiment in this context is an empirical study that tests some hypothesis. For example, what is the impact of solar energy supply on customer prices? Or on the higher complexity end, discover dominance relationships among broker strategies -- see for example Jordan, Patrick R., Christopher Kiekintveld, and Michael P. Wellman. 2007. “Empirical Game-Theoretic Analysis of the TAC Supply Chain Game.” In Proceedings of the 6th International Joint Conference on Autonomous Agents and Multiagent Systems, 193:1–193:8. AAMAS ’07. New York, NY, USA.

## Experiment design
An experiment typically involves a hypothesis, a baseline, a treatment, and an analysis that determines whether the treatment fails the null hypothesis with at least some level of confidence, typically 95%. A good reference is Paul Cohen's book _Empirical Methods for Artificial Intelligence_ (MIT Press 1995). [Eric Sodomka's paper on empirical studies](http://tac.cs.umn.edu/papers/aaai07.pdf) gives good background on controlling exogenous variability in an experimental setup like Power TAC.

The baseline is just a well-defined setup of server and broker configuration. A treatment is some variation on the baseline. It could be removing or adding one or more brokers, swapping out one or more brokers, changing some aspect of server configuration. Note that changing configuration in a broker is really the same thing as swapping out a broker. For larger changes, it's often helpful to define a "trajectory" between the baseline and the treatment to see how the system behaves along that path. So if the treatment is 10,000 electric vehicles, then the trajectory might run from 100 to 10,000 in several steps. We call the baseline and the set of steps in the treatment an _experiment set_.  The baseline and each step in the trajectory is an _experiment instance_.

## Running an experiment

## Analyzing results