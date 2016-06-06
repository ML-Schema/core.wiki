**Minutes from the ML Schema call June 6, 2016**

Decisions:
* Documentation: extend the text, finish UML-based figure, add another figure with an example concerning instances; 
Should we mention use cases (OpenML)?
* Properties: better not to restrict domain and ranges (or not too much) in order to not prevent interoperability and re-use (see for instance the recent talk of Michael Uschold at Know@LOD2016)
* To release quickly a draft document and a call for feedback to the W3C mailing list and some other mailing lists (semantic web, machine learning) 
* Create Twitter account? (also for disseminating the news on draft model)
* The importance of tools; To check openML2rdf code (@Joaquin); Converter from RDF to JSON-LD and back available from OpenML 
* another use case (@Pance?)

**Minutes from the ML Schema call May 23, 2016**

Decisions:
* to add a link between Run and HyperParameterSetting to reflect that HyperParameterSetting is an input to Run (OpenML follows similar modeling) --> [Issue #19](https://github.com/ML-Schema/core/issues/19) 
* to make optional that Task is "definedOn some evaluation specification"; instead reverse this relation and make a link from EvalutionSpecification to Task (e.g.: isAssociatedWith) --> [Issue #20](https://github.com/ML-Schema/core/issues/20)
* feature & data (issue #15): do no more than there is now and leave it as it is now 
* to make optional that Run "has output some model evaluation"  --> [Issue #21](https://github.com/ML-Schema/core/issues/21)
* ML software ([Issue #18](https://github.com/ML-Schema/core/issues/18)): yes, it is good to incorporate it; at the end we can simply add a class Software and use an external vocabulary / ontology (such as software ontology SWO or https://en.wikipedia.org/wiki/DOAP) to model whatever is needed such as a library name (scikit-learn, RapidMiner, ...), a version, a project name etc.   
* use gh-page so it is more convenient to view the documentation --> DONE
* to decide what to do further with the diagram
* to create an issue on whether (and how) we should model relations' domains and ranges --> [Issue #22](https://github.com/ML-Schema/core/issues/22)