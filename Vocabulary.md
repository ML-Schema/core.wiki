ML-Schema — Machine Learning Schema — provides a model for expressing data mining and machine learning algorithms, datasets, and experiments. This section introduces the core of the ML-Schema model, namely the classes (types) that are used to represent the majority of the cases.

### Task?
Property | Value
--- | ---
Description | A formal description of a process that needs to be completed (e.g. based on inputs and outputs)
OpenML | TaskType
DMOP | DM-Task
OntoDM | 
Exposé | Objective
MEX | 

OpenML differentiates a TaskType (e.g. classification) and Task instances. The tasktype defines which types of inputs are given (e.g. a dataset, train-test splits, optimization measures) and which outputs are expected (e.g. a model, predictions,...). A Task contains specific dataset, splits, etc... It can be seen as an individual as the class.

DMOP: DM-Task: A task in general is any piece of work that is undertaken or attempted [SUMO]. A DM-Task is any task that needs to be addressed in the data mining process. DMOP's DM-Task hierarchy models all the major task classes.
Top-level of DMOP's task hierarchy
DM-Task
   CoreDM-Task
     DataProcessingTask
     HypothesisApplicationTask
     HypothesisEvaluationTask
     HypothesisProcessingTask
     InductionTask
       ModelingTask
         DescriptiveModelingTask
         PredictiveModelingTask
       PatternDiscoveryTask

### Algorithm?
Property | Value
--- | ---
Description | the algorithm regardless software implementation
OpenML | None
DMOP | DM-Algorithm
OntoDM | 
Exposé | Algorithm Specification
MEX | 

OpenML doesn't abstract over algorithms, it just has 'implementations'. We tried this, but it is too hard to maintain: algorithms can be weird hybrids, and can behave differently based on a parameter setting (e.g. Bagged Trees and Random Forests, or gradient boosting and other types of boosting). You also need to look into the code to see what an algorithm is really doing, which is not always possible. Instead, to organize implementations, OpenML has 'tags', so that anybody can tag algorithms with certain keywords. Hence, hybrid algorithm can have multiple tags.

DMOP: DM-Algorithm: An algorithm in general is a well defined sequence of steps that specifies how to solve a problem or perform a task. It typically accepts an input and produces an output.  A DM algorithm is an algorithm that has been designed to perform any of the DM tasks, such as feature selection, missing value imputation, or modeling (or induction). The higher-level classes of the DM-Algorithm hierarchy correspond to DM-Task types. Immediately below are broad algorithm families or what data miners more commonly call paradigms or approaches. The Algorithm hierarchy bottoms out in individual algorithms such as CART, Lasso or ReliefF. A particular case of a DM algorithm is a Modeling (or Learning) algorithm, which is a well-defined procedure that takes data as input and produces output in the form of models or patterns. 

### Operator?
Property | Value
--- | ---
Description | ...
OpenML | Flow
DMOP | DM-Operator
OntoDM | 
Exposé | AlgorithmImplementation
MEX | 

OpenML doesn't distinguish 'operators' and 'workflows', because the line is very blurry. Some algorithms have complex internal workflows. Also, many environments (R, Matlab,...) don't have the concept of operator. They just have function calls, which are part of scripts. Hence, in OpenML, everything is called a Flow, and everything is composite. A flow (algorithm) can have subcomponents (and they in turn can have subcomponents).

DMOP: DM-Operator: a programmed, executable implementation of a DM-Algorithm.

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