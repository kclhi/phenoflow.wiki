Phenoflow structures its definition according to a standard model. This model is based upon the [workflow paradigm](https://www.commonwl.org/v1.0/CommandLineTool.html)[^1], which is designed to support reproducibility more widely. 

![model](uploads/805e3542afa2906b555704acc0aaa724/model.png)

Salient features of the Phenoflow model are:

* The separation of a phenotype into a set of steps.
* A full population of patient data is passed between the steps sequentially.

* The information in each step can be separated into three conceptual layers:
  * Abstract:
    * _name_ - the name of the step, usually a short ID summarising its functionality 
    * _description_ - a longer description of the functionality of the step
    * _type_ - a classification of the step under a given ontology (examples below).
  * Functional
    * Inputs:
      * _name_ - the name of the step input, usually a short ID summarising it.
      * _description_ - a longer description of the input
    * Outputs:
      * _name_ - the name of the step output, usually a short ID summarising it.
      * _description_ - a longer description of the output
      * _extension_ - the type of the data output from a step
  * Computational
    * Implementations:
      * _language_ - the language of this implementation unit
      * _path_ - a path to this implementation unit
* Connecting the information in the model with an actual set of implementation units, one for each step, creates a complete computable phenotype.

* The first step in a phenotype is a _connector_ (types currently _load_ or _external_), designed to extract data from a datasource _without_ performing any processing on that data, and pass it to the second step.
* The final step in a phenotype outputs results to disc (type _output_).
* Other steps in a definition are designed to describe the logic of the phenotype (types currently _logic_ and _boolean_).

* Logic steps are further divided into _case_ steps and _exclusion_ steps. 
  * _case_ steps output a truth value for each patient in the population determining, based upon the piece of logic that step contains, whether they should be a member of the resulting cohort. The output of a _case_ step does not affect any subsequent steps. As such, the steps are in a disjunction relationship, and only one must be true in order for a patient to be considered as having the condition being modelled. 
  * _exclusion_ steps determine whether an individual should be excluded based on not meeting certain criteria. Any _case_ steps following a positive exclusive step cannot be marked as cases.

* Branched logic is represented by 'flattening' each branch into a nested workflow (phenotype). The outputs from these workflows can thus be single truth values, referenced from individual steps.
  * Within a branch, for each member of the population, _case_ steps must all be `true` in order for the branch value to be satisfied, and no _exclusion_ steps must be satisfied. 

These features prioritise _both_ **computable realisation** and **generality** by having the description of the definition's logic (abstract and functional) separate from details of its implementation (computational), and the implementation itself, while retaining connectivity between the two; **composability**, by ensuring steps are distinct from each other, and, when steps need to be connected (i.e. they are in a branch), those steps are represented as a nested workflow that has a single overall truth value that can be output from a step; and **clarity** by ensuring multiple descriptions of the same logic are provided.

[^1]: The Phenoflow model might be described as an informal subset of CWL.