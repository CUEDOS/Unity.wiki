This section explains the structure and rationale of the advanced drone prefab, as well as the responsibilities and concerns of each component on a macro level.
For the scalable success of CUEDOS and the advanced drone prefab within it, the components need to be configurable to a wide variety of use cases. The use cases range from the accurate reproduction of motion and performance for counter unmanned aerial vehicle projects to modelling delivery networks. The following user requirements where determined by the CUEDOS developer group, who each have distinct research use cases for the prefab.
### User requirements:
* The prefab must be easy to integrate into existing or new projects.
* The prefab must be agile in its ability to be configured.
* The prefab must be suitable for small to large scale experiments.
* The micro-processes should be easy to understand and troubleshoot.

### Derived requirements:
* The prefab must work as a standalone and should not require hard coding into a project.
* Components must be able to be disabled without causing the prefab to fail.
* Functions should only run when inputs change in a way that would affect the output.
* Components should be given logical responsibilities and names so a similar debugging strategy to their physical world counterparts can be applied.
* Components should have custom editors which display debugging values, as well as error reporting and error correction.
