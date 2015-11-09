ML-Schema — Machine Learning Schema — provides a model for expressing data mining and machine learning algorithms, datasets, and experiments. This section introduces the core of the ML-Schema model, namely the classes (types) that are used to represent the majority of the cases.

### Task?
Property | Value
--- | ---
Description | A formal description of a process that needs to be completed (e.g. based on inputs and outputs)
OpenML | TaskType
DMOP | Task
OntoDM | 
Exposé | Objective
MEX | 

OpenML differentiates a TaskType (e.g. classification) and Task instances. The tasktype defines which types of inputs are given (e.g. a dataset, train-test splits, optimization measures) and which outputs are expected (e.g. a model, predictions,...). A Task contains specific dataset, splits, etc... It can be seen as an individual as the class.

### Algorithm?
Property | Value
--- | ---
Description | the algorithm regardless software implementation
OpenML | None
DMOP | Algorithm
OntoDM | 
Exposé | Algorithm Specification
MEX | 

OpenML doesn't abstract over algorithms, it just has 'implementations'. We tried this, but it is too hard to maintain: algorithms can be weird hybrids, and can behave differently based on a parameter setting (e.g. Bagged Trees and Random Forests, or gradient boosting and other types of boosting). You also need to look into the code to see what an algorithm is really doing, which is not always possible. Instead, to organize implementations, OpenML has 'tags', so that anybody can tag algorithms with certain keywords. Hence, hybrid algorithm can have multiple tags.

### Operator?
Property | Value
--- | ---
Description | ...
OpenML | Flow
DMOP | Operator / AlgorithmImplementation
OntoDM | 
Exposé | AlgorithmImplementation
MEX | 

OpenML doesn't distinguish 'operators' and 'workflows', because the line is very blurry. Some algorithms have complex internal workflows. Also, many environments (R, Matlab,...) don't have the concept of operator. They just have function calls, which are part of scripts. Hence, in OpenML, everything is called a Flow, and everything is composite. A flow (algorithm) can have subcomponents (and they in turn can have subcomponents).

### Operation?
Property | Value
--- | ---
Description | ... ? What is the difference with Process (see below)?
OpenML |
DMOP | Operation / AlgorithmExecution
OntoDM | 
Exposé |
MEX | 

### Data?
Property | Value
--- | ---
Description | ... This needs to be defined better. E.g. can it be a file, or a simple string?
OpenML | Data (Dataset, Train-test splits, Predictions, Models, ...)
DMOP | Data
OntoDM | 
Exposé | Information Content Entity (from BFO)
MEX | 

### Hypothesis?
Property | Value
--- | ---
Description | ...
OpenML | None
DMOP | Hypothesis / Generalization (With subclasses: Model, PatternSet)
OntoDM | 
Exposé | None
MEX | 

OpenML has 'studies' which can be about testing a specific hypothesis, but this is not formally specified

### Workflow?
Property | Value
--- | ---
Description | ...
OpenML | Flow
DMOP | Workflow (i.e., specification)
OntoDM | 
Exposé | None
MEX | 

See remark above about OpenML and flows

### Process?
Property | Value
--- | ---
Description | ...
OpenML | Run
DMOP | Process (i.e., execution)
OntoDM | 
Exposé | AlgorithmApplication
MEX | 

### Experiment?
Property | Value
--- | ---
Description | generic informations of given experiment
OpenML | Study
DMOP | Experiment (i.e., something that resembles a bundle in PROV, e.g. `prov:Bundle`)
OntoDM | 
Exposé | None
MEX | 

### Measure?
Property | Value
--- | ---
Description | the performed measure(s) for given execution - What measures? Evaluation measures, distance measures, loss functions?
OpenML | Function
DMOP | 
OntoDM | 
Exposé | Function
MEX | 