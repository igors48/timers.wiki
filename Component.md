The part of the UI screen.  
An array of the components represents the UI screen.  
Has the state.   
The state can be changed from some FreeRTOS tasks  

Component API  
* box (x, y, w, h)  
* state 
* `onTouch(component)` (async) - changes the component`s state
* `render(component, watchState, tftApi)` - renders the component`s state  
* `newState(component, watchState)` - compares the new state with previous. returns true if render needed

