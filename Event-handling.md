## Touchscreen events
type: `up`/`down`/`move`   
coords: global screen coords

The producer put those events in the bounded queue.  
The consumer, when the `down` event happens.   
1. Finds target component by coordinates.  
2. Peeks items from the queue ignoring `move` events while `up` event happens.    
3. If up event happened inside the target component box - then calls onClick event handler of this component.  

## Component events
In the beginning, only onClick events are handled.   
Each component has a pointer to a function that should be called in case of an onClick event.
 
 