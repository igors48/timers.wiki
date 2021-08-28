The part of the UI screen.  
An array of the components represents the UI screen.  
Maintain the state.   
The state can be changed from some FreeRTOS tasks or from other components

### Palette
All the components use predefined palette colors only:  
* `black` - just black color  
* `information` - color for information components  
* `interaction` - color for interactive components  
* `attention` - color for components which are required user attention  

### Properties
* bounding box (x, y, w, h)  
* state 

### Render API
* `newState(component, watchState)` - compares the new state with previous. returns true if render needed
* `render(component, watchState, tftApi)` - renders the component`s state  

### Touch Event API
* `onTouch(component, x, y)` - called when user touched screen   
* `onMove(component, x, y)` - called when user moving touch point 
* `onRelease(component, x, y)` - called when user released touch screen  

