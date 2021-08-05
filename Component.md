The part of the UI screen.  
An array of the components represents the UI screen.  
Has the state.   
The state can be changed from some FreeRTOS tasks  

struct  
* box   
* componentMutex
* state (can be NULL)
* `onTouch(mutex, state)` (async) 
* `render(watchState, componentState, tftApi)` 

Render function receives defensive copies of watchState, componentState.    
In case of a defensive copy of the component's state could not be created - the render function skipped. 