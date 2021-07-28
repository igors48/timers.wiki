State rendering process. 
1. take a snapshot copy of the state. 
2. call each function from the set of render functions. 

Render function parameters. 
* rect 
* state
* tftApi

Render can be conditional. If so - diff test function should be provided. That diff function compares two versions of the state (previous and current). If there are changes then the related render function is called.
