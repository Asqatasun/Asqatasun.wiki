## Rules input/output
### Input

* DOM
* CSS "XML-ised"

@@@to be completed with more details

### Output
A test can produce a result with 3 levels of informations : 
* Level1 (mandatory) -> PROCESS_RESULT that handles the final result of the test (and the total number of elements implied by the test)
* Level2 (mandatory) -> PROCESS_REMARK that can be either a general message associated with the result, or a message associated with an element of the DOM that needs to be treated. In this case, the type of the element, its result regarding the test, its position (line number), the source code representing it are automatically saved.
* Level3 (optional) -> EVIDENCE_ELEMENT that can store additionnal informations about the DOM element to help the qualification and thus the resolution.

## The main interfaces

### The `ElementSelector`
#### Explanation
This interface defines a selection applied to the DOM, to set the scope of the rule, and thus its applicability

#### The existing ElementSelector implementations 
Here is a not exhaustive list of existing ElementSelector implementations : 