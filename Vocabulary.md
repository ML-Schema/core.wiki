ML-Schema — Machine Learning Schema — provides a model for expressing data mining and machine learning algorithms, datasets, and experiments. This section introduces the core of the ML-Schema model, namely the classes (types) that are used to represent the majority of the cases.

### Task
Property | Value
--- | ---
Description | A formal description of a process that needs to be completed (e.g. based on inputs and outputs). A Task is any piece of work that needs to be addressed in the data mining process. 
Example Classes | Classification, Regression, Clustering, Feature Selection, Missing value imputation,...
Example Individuals | Classification on Dataset Iris 
OpenML | TaskType
DMOP | DM-Task
OntoDM | "Data Mining Task"
Exposé | Objective
MEX | N/A

##### OpenML
OpenML differentiates a TaskType (e.g. classification) and Task instances. The tasktype defines which types of inputs are given (e.g. a dataset, train-test splits, optimization measures) and which outputs are expected (e.g. a model, predictions,...). A Task contains specific dataset, splits, etc... It can be seen as an individual as the class.

##### DMOP
DM-Task: A task in general is any piece of work that is undertaken or attempted [SUMO]. A DM-Task is any task that needs to be addressed in the data mining process. DMOP's DM-Task hierarchy models all the major task classes.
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

##### OntoDM
OntoDM defines a data mining task as an objective specification that specifies the objective that a data mining algorithm needs to achieve when executed on a dataset to produce as output a generalization. It is represented as a subclass of the IAO: objective specification class, where objective specification is a directive information entity that describes and intended process endpoint. The data mining task is directly dependent of the datatypes of the data examples on which the task is defined, and is included directly in the task representations. This allows us to represent tasks defined on arbitrarily complex datatypes. The definition of data mining algorithm and generalizations is strongly dependent on the task definition.

OntoDM contains a taxonomy of data mining tasks. At the first level, we differentiate between four major task classes: predictive modelling task, pattern discovery task, clustering task, and probability distribution estimation task. Predictive modelling task is worked out in more detail. Since, a predictive modeling task is defined on a pair of datatypes (one describing the part of the data example on the descriptive side and the other describing the part of the data example on the target/output side), we differentiate between primitive output prediction tasks (that include among others the traditional ML tasks such as classification and regression) and structured output prediction tasks (that include among others tasks such as multi-label classification, multi-target prediction, hierarchical multi-label classification).

##### MEX
MEX has a higher level of abstraction, designed for representing ML executions and related metadata and not DM tasks. There are specific classes for representing specific **ML** standards. This information could be obtained from [Learning Problem](http://mex.aksw.org/mex-algo#LearningProblem) + [Learning Method](http://mex.aksw.org/mex-algo#LearningMethod) + [Algorithm Class](http://mex.aksw.org/mex-algo#AlgorithmClass) in a more concise level though.

**Learning Problem**
* e.g.: Association, Classification, Clustering, Metaheuristic, Regression, Summarization, ... 

**Learning Method**
* e.g.: Supervised Learning, Unsupervised Learning, Semi-supervised Learning, Reinforcement Learning, ...

**Algorithm Class**
* ANN, ILP, Bagging, Bayes Theory, Boosting, Clustering, Decision Trees, Genetic Algorithms, Logical Representations, Regression Functions, Rules, Support Vector Networks, ...

### Algorithm?
Property | Value
--- | ---
Description | the algorithm regardless software implementation
OpenML | None
DMOP | DM-Algorithm
OntoDM | "Data Mining Algorithm"
Exposé | Algorithm Specification
MEX | mexalgo:Algorithm

##### OpenML
OpenML doesn't abstract over algorithms, it just has 'implementations'. We tried this, but it is too hard to maintain: algorithms can be weird hybrids, and can behave differently based on a parameter setting (e.g. Bagged Trees and Random Forests, or gradient boosting and other types of boosting). You also need to look into the code to see what an algorithm is really doing, which is not always possible. Instead, to organize implementations, OpenML has 'tags', so that anybody can tag algorithms with certain keywords. Hence, hybrid algorithm can have multiple tags.

##### DMOP
DM-Algorithm: An algorithm in general is a well defined sequence of steps that specifies how to solve a problem or perform a task. It typically accepts an input and produces an output.  A DM algorithm is an algorithm that has been designed to perform any of the DM tasks, such as feature selection, missing value imputation, or modeling (or induction). The higher-level classes of the DM-Algorithm hierarchy correspond to DM-Task types. Immediately below are broad algorithm families or what data miners more commonly call paradigms or approaches. The Algorithm hierarchy bottoms out in individual algorithms such as CART, Lasso or ReliefF. A particular case of a DM algorithm is a Modeling (or Learning) algorithm, which is a well-defined procedure that takes data as input and produces output in the form of models or patterns. 

##### OntoDM
In OntoDM, we differentiate between three aspects of algorithms: algorithm as a specification, algorithm as an implementation, and the process of executing an algorithm. Data mining algorithm (as a specification) is represented as a subclass of IAO: algorithm. In this sense, a data mining algorithm is defined as an algorithm that solves a data mining task and as a results outputs a generalization and is usually published/described in some document (journal/conference/workshop publication or a technical report).

data mining algorithm _has-part_ data mining task

data mining algorithm _has-part_ generalization specification

data mining algorithm _has-part_ IAO:document

In OntoDM, we give a higher level taxonomy of algorithms. At the first level, we differentiate between single generalization algorithms (algorithms that produces a single generalization as a result) and ensemble algorithms (algorithms that produce an ensemble of generalizations as a result). At the second level, the taxonomy follows the taxonomy of tasks. This modular and generic approach allows easy extensions to characterize each algorithm class with its own distinctive set of characteristics that can be represented as qualities.
##### MEX
MEX: sharing the problem stated by OpenML, we label high levels of ML algorithms in [Algorithm](http://mex.aksw.org/mex-algo#Algorithm) class instead of specific algorithm characterisations. As much as more precise information is needed, related classes could be instantiated, such as [Learning Problem](http://mex.aksw.org/mex-algo#LearningProblem) + [Learning Method](http://mex.aksw.org/mex-algo#LearningMethod) + [Algorithm Class](http://mex.aksw.org/mex-algo#AlgorithmClass) + [Implementation](http://mex.aksw.org/mex-algo#Implementation). The _#tag_ component looks like an interesting solution and will be implemented in the next release as well.

### Implementation
Property | Value
--- | ---
Description | An executable implementation of a machine learning algorithm, script, or workflow. It is versioned, and sometimes belongs to a library (e.g. WEKA)
Example Classes | Implementation
Example Individuals | SVMlib, weka.J48, rapidminer.RandomForest
OpenML | Flow / implementation
DMOP | DM-Operator / DM-Workflow
OntoDM | "Data mining algorithm implementation"
Exposé | AlgorithmImplementation
MEX | mexalgo:Implementation

##### OpenML
OpenML doesn't distinguish 'operators' and 'workflows', because the line is very blurry. Some algorithms have complex internal workflows. Also, many environments (R, Matlab,...) don't have the concept of operator. They just have function calls, which are part of scripts. Hence, in OpenML, everything is called a Flow, and everything is composite. A flow (algorithm) can have subcomponents (and they in turn can have subcomponents).

##### DMOP
DMOP: DM-Operator: a programmed, executable implementation of a DM-Algorithm.

##### OntoDM
In OntoDM, we represent a data mining algorithm implementation as a subclass of OBI: plan and is a concretization of a data mining algorithm. Data mining algorithms have as qualities parameters that are described by a parameter specification. A parameter is a quality of an algorithm implementation,and it refers the data provided as input to the algorithm implementation that influences the flow of the execution of algorithm realized by a data mining operator that has information about the specific parameter setting used in the execution process.

data mining algorithm implementation _is-concretization-of_ data mining algorithm

data mining algorithm implementation _has-quality_ parameter

paremeter specification _is-about_ parameter

##### MEX
MEX: Implementation in MEX is meant to represent the **Software Implementation** and has no link to the algorithm itself. Examples are Weka, SPSS, Octave, DL-Learner.

### Process
Property | Value
--- | ---
Description | An execution of an implementation on a machine (computer). It is limited in time (has a start and end point), can be successful or failed.
Example Classes | SimpleProcess
Example Individuals | Process running SVMlib on Iris on Machine m on timestamp t
OpenML | Run
DMOP | DM-Process (i.e., execution)
OntoDM | "Data mining algorithm execution"
Exposé | AlgorithmApplication
MEX | This information is stored in mexcore:Execution (singly mexcore:SingleExecution, collectively mexcore:OverallExecution)

##### DMOP
DMOP: DM-Operation: a process in which a DM-Operator is executed. Synonym: DM-OperatorExecution.

##### OntoDM
In OntoDM, we represent a data mining algorithm execution as subclass of SWO:information processing, which is an OBI:planned process. Planned processes realize a plan which is a concretization of a plan specification. In that sense, data mining algorithm execution realize a data mining algorithm implementation which is a concretization of a data mining algorithm specification. It is characterized by its 

data mining algorithm execution _achieves-planned-objective_ data mining task

data mining algorithm execution _has-specified-input_ DM-dataset

data mining algorithm execution _has-specified-output_ generalization

data mining algorithm execution _realizes_ data mining operator

data mining operator role-of data mining algorithm implementation


### Data
Property | Value
--- | ---
Description | ... This needs to be defined better. E.g. can it be a file, or a simple string?
Example Classes | Dataset, Train-test splits, Predictions
Example Individuals | Iris
OpenML | Data
DMOP | DM-Data
OntoDM | 
Exposé | Information Content Entity (from BFO)
MEX | mexcore:Dataset (as metadata)

DMOP: DM-Data: In SUMO, Data is defined as 'an item of factual information derived from measurement or research' [http://sigma.ontologyportal.org:4010/sigma/WordNet.jsp?word=data&POS=1]
In IAO, Data is an alternative term for 'data item' =def 'an information content entity that is intended to be a truthful statement about something (modulo, e.g., measurement precision or other systematic errors) and is constructed/acquired by a method which reliably tends to produce (approximately) truthful statements.' [http://purl.obolibrary.org/obo/IAO_0000027]
In the context of DMOP, DM-Data is the generic term that englobes different levels of granularity: data can be a whole dataset (one main table and possibly other tables), or only a table, or only a feature (column of a table), or only an instance (row of a table), or even a single feature-value pair.

In MEX, it is possible to represent even each instance (mexcore:Example) and each feature (mexcore:Feature) of the dataset.

### ModelRepresentation
Property | Value
--- | ---
Description | A representation (serialization) of a model that can be stored as a file. It needs to be loaded by a program in order to predict.
Example Classes | WEKA.Classifier,...
Example Individuals | A description of a decision tree built on Iris as a .model file
OpenML | Model (subset of Data)
DMOP | 
OntoDM | 
Exposé | None
MEX | None


DMOP: By Hypothesis we actually meant roughly ML models. We introduced the concept of a 'hypothesis' to differentiate ML models from pattern sets.
DM-PatternSet: A pattern set, as opposed to a model which by definition has global coverage, is a set of local hypotheses, i.e. each applies to a limited region of the sample space.


### Model
Property | Value
--- | ---
Description | A generalization of a set of training data, a process, able to predict values for unseen instances.
Example Classes | Decision tree, Rule set, Clusterings, Pattern set, Bayesian Network, Neural net, Probability Distribution,...
Example Individuals | Decision tree built on Iris
OpenML | None
DMOP | DM-Hypothesis (with main subclasses: DM-Model, DM-PatternSet)
OntoDM | 
Exposé | None
MEX | None


DMOP: By Hypothesis we actually meant roughly ML models. We introduced the concept of a 'hypothesis' to differentiate ML models from pattern sets.
DM-PatternSet: A pattern set, as opposed to a model which by definition has global coverage, is a set of local hypotheses, i.e. each applies to a limited region of the sample space.

### Workflow?
Property | Value
--- | ---
Description | ...
OpenML | Flow
DMOP | DM-Workflow (i.e., specification)
OntoDM | 
Exposé | None
MEX | mexcore:ExperimentConfiguration

See remark above about OpenML and flows

### Experiment?
Property | Value
--- | ---
Description | generic informations of given experiment
OpenML | Study
DMOP | DM-Experiment (i.e., something that resembles a bundle in PROV, e.g. `prov:Bundle`)
OntoDM | 
Exposé | None
MEX | mexcore:Experiment

### Measure?
Property | Value
--- | ---
Description | the performed measure(s) for given execution - What measures? Evaluation measures, distance measures, loss functions?
OpenML | Function
DMOP | HypothesisEvaluationMeasure
OntoDM | 
Exposé | Function
MEX | mexperf:PerformanceMeasure

DMOP: there is a concept 'Measure' in DMOP, but it seems more broader than that. E.g. it has subclasses: ComputationalComplexityMeasure, HypothesisEvaluationMeasure, and ModelComplexityMeasure. 