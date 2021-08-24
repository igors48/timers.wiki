There are two kinds of events:
1. Watch events
2. Component events
### Watch events
type: `onTouch` - if the user touched and released around the same point of the screen.  
coords: global screen coordinates.  
handling:  
1. Finds target component by coordinates.  
2. Calls `onTouch` function of target components

Each component can provide it is own implementation of `onTouch` handler or can use default NOOP implementation.  
### Component events
Each component can declare a handler function that can handle events from another component.  
Handle means - modification the state of the component.  
 
 