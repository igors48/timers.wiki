The part of UI screen.  
An array of the components represents the UI screen.
First element of the array it is the root component, others are child components.  
Maintains the state.   

struct  
* box   
* stateMutex
* state (can be NULL)
* `onTouch(mutex, state)` (async) 
* `render(watchState, componentState, tftApi)` 

Render function receives defensive copies of watchState, componentState.    
In case of a defensive copy of the component's state could not be created - the render function skipped. 