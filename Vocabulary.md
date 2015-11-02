ML-Schema — Machine Learning Schema — provides a model for expressing data mining and machine learning algorithms, datasets, and experiments. This section introduces the core of the ML-Schema model, namely the features that are used to represent the majority of the cases.

Term | Short Description | OpenML | DMOP | OntoDM | Exposé | MEX
--- | --- | --- | --- | --- | --- | ---
Task? | | | Task | | |
Algorithm?| the algorithm regardless software implementation | | Algorithm | | |
Operator?| | | Operator / AlgorithmImplementation | | |
Operation?| | | Operation / AlgorithmExecution | | |
Data?| | | Data | | |
Hypothesis?| | | Hypothesis / Generalization (With subclasses: Model, PatternSet) | | |
Workflow?| | | Workflow (i.e., specification) | | |
Process?| | | Process (i.e., execution) | | |
Experiment?| generic informations of given experiment| | Experiment (i.e., something that resembles a bundle in PROV, e.g. `prov:Bundle`) | | |
Measure?| the performed measure(s) for given execution | | | | |